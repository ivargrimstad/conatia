# Eclipse Conatia

[![TCK](https://github.com/ivargrimstad/conatia/actions/workflows/tck.yml/badge.svg?branch=main)](https://github.com/ivargrimstad/conatia/actions/workflows/tck.yml?query=branch%3Amain)

Eclipse Conatia is an implementation of
[Jakarta Agentic Artificial Intelligence 1.0](https://github.com/jakartaee/agentic-ai).
It is built entirely on CDI and has no runtime dependencies beyond what a Jakarta EE
server provides. GlassFish 9 is the primary runtime.

```java
@Agent
public class FraudDetectionAgent {

    @Inject
    LargeLanguageModel llm;

    @Trigger
    public void onTransaction(BankTransaction transaction) {}

    @Decision
    public Result checkFraud(BankTransaction transaction) {
        Fraud fraud = llm.query("Is this transaction fraudulent? Answer as JSON. {}", Fraud.class, transaction);
        return new Result(fraud.suspected(), fraud);
    }

    @Action
    public void alert(Fraud fraud, BankTransaction transaction) { ... }
}

// anywhere in the application
@Inject Event<BankTransaction> transactions;
transactions.fire(transaction);   // runs one workflow
```

## Modules

| Module | Purpose |
|---|---|
| `conatia-core` | The CDI portable extension, workflow engine, `@WorkflowScoped` context, `LargeLanguageModel` facade and model providers. An OSGi bundle for GlassFish's `modules/` directory. |
| `conatia-tck` | Runs the official Jakarta Agentic AI TCK against GlassFish with Conatia installed. |

## Installing in GlassFish

Copy two bundles into GlassFish, set one JVM option and restart the server. Conatia goes into
`glassfish/modules`, the way GlassFish ships Eclipse Krazo. The API goes into
`glassfish/modules/autostart`:

```sh
mvn install
cp ~/.m2/repository/jakarta/agentic-ai/jakarta.agentic-ai-api/1.0.0-SNAPSHOT/jakarta.agentic-ai-api-1.0.0-SNAPSHOT.jar \
   $GLASSFISH_HOME/glassfish/modules/autostart/jakarta.agentic-ai-api.jar
cp conatia-core/target/conatia-core-1.0.0-SNAPSHOT.jar \
   $GLASSFISH_HOME/glassfish/modules/conatia-core.jar
$GLASSFISH_HOME/bin/asadmin create-jvm-options -Dfelix.fileinstall.noInitialDelay=true
$GLASSFISH_HOME/bin/asadmin restart-domain
```

The API bundle must be resolved before the first application is deployed. GlassFish decides which
classes are beans from a class model that only sees packages of resolved bundles. If the API bundle
isn't resolved yet, `@Agent` and `@WorkflowScoped` aren't recognised in the first deployment after a
restart, so agents without a built-in scope such as `@ApplicationScoped` are silently not discovered.

- **The API goes in `autostart`.** GlassFish resolves bundles in `modules` lazily, but starts the
  bundles in `autostart` when the server starts.
- **The JVM option is needed too.** GlassFish starts the `autostart` bundles one at a time, in the
  order the file system lists them, which differs between machines. Felix FileInstall, which is also
  in `autostart`, holds a lock through its 5 second initial delay. If ConfigAdmin starts after it,
  the start-level thread waits for that lock, so on some machines the API bundle is started only
  about 5 seconds after the server, too late for an application deployed right after startup.
  `felix.fileinstall.noInitialDelay=true` makes FileInstall scan at once instead of sleeping with
  the lock held.

Applications then depend on the API with `provided` scope:

```xml
<dependency>
    <groupId>jakarta.agentic-ai</groupId>
    <artifactId>jakarta.agentic-ai-api</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

## Choosing a model

The `LargeLanguageModel` facade does everything the specification defines:
`{}` placeholder rendering, JSON Binding conversion, exception mapping and per-workflow
conversational state. It hands a rendered request to a `org.eclipse.conatia.spi.ChatModel`,
which only transports it. The model is chosen on first use:

1. A CDI bean of type `ChatModel` in the application, if there is one.
2. Otherwise the provider named by `conatia.llm.provider`.

Configuration is read through MicroProfile Config, so it can come from
`META-INF/microprofile-config.properties`, system properties or environment variables
(`CONATIA_LLM_PROVIDER`, and so on).

| Provider | Endpoint | Settings (`conatia.llm.*`) |
|---|---|---|
| `anthropic` | Anthropic Messages API, `anthropic-version: 2026-10-21` | `api-key` (or `ANTHROPIC_API_KEY`), `model` (default `claude-opus-5-5`), `max-tokens` (16000), `effort` (`low` to `max`), `fallbacks` (`default` or `none`), `system`, `base-url`, `timeout` (seconds) |
| `openai` | OpenAI Chat Completions | `model` (required), `api-key` (or `OPENAI_API_KEY`), `temperature`, `max-tokens`, `system`, `base-url`, `timeout` |
| `ollama` | Ollama's OpenAI-compatible endpoint, default `http://localhost:11434/v1` | `model` (required), plus the `openai` settings |
| `tck` | The deterministic model the TCK requires: echo, `[tck:fail]` and `[tck:history]` | none |

```properties
# META-INF/microprofile-config.properties
conatia.llm.provider=anthropic
conatia.llm.model=claude-opus-5-5
conatia.llm.system=You review bank transactions for fraud.
```

With `anthropic`, refusal fallbacks (`"fallbacks": "default"`, beta
`server-side-fallback-2026-07-01`) are on by default for the models that support them.
A refusal that still stands surfaces as `LLMException`. Set `conatia.llm.fallbacks=none` to
turn fallbacks off.

The providers use the Jakarta REST client API and JSON-P provided by the server, so they add
no libraries. To use any other model or SDK, implement `ChatModel` as a CDI bean, or
implement `ChatModelFactory` and register it with `ServiceLoader` so that
`conatia.llm.provider` can select it. `LargeLanguageModel.unwrap` returns the `ChatModel`, or
whatever the model's own `unwrap` exposes, such as an SDK client.

## How it works

- **Discovery.** `@Agent` is a stereotype, so agents are discovered in annotated mode. The
  extension introspects each agent class, including inherited phase methods. It reads the
  class file to get the real source declaration order and to tell `@Action(order = 0)` apart
  from `@Action`. Every rule the specification makes a deployment error fails deployment:
  trigger count, outcome count, more than one phase on a method, mixed ordering, scope, general
  observers on `@WorkflowScoped` agents, and void return types.
- **Triggering.** The extension removes `@Observes` from the trigger and registers its own
  observer for the event type, honouring the parameter's qualifiers, `@Priority`, transaction
  phase and `@ObservesAsync`. Each event starts a workflow on the firing thread.
- **Workflow context.** Each workflow activates its own `@WorkflowScoped` context, which
  destroys its instances when the workflow ends, whether it completes, stops at a decision or
  fails. Workflows nest, so an event fired from a phase can start another agent's workflow.
- **Phases** are invoked on the agent's contextual reference, so interceptors such as
  `@Transactional` apply. Parameters resolve in the specification's order: triggering event,
  most recent earlier result, `LargeLanguageModel`, the exception (in `@OnException` methods),
  then CDI. Parameters with constraints are validated with Jakarta Validation before the call.
- **Errors.** The most specific `@OnException` method handles a failed phase. If it returns
  normally, the workflow continues with the next step, also when the failure was a parameter
  failing validation. If the handler throws, the exception reaches whoever fired the event.
  Unchecked exceptions are not wrapped.

## Building and testing

```sh
mvn install                     # core, its tests, and the TCK on GlassFish
mvn -pl conatia-core test      # in-JVM tests on Weld SE only
```

The TCK module unpacks GlassFish, copies the API and Conatia bundles into its `modules`
directory, adds `-Dfelix.fileinstall.noInitialDelay=true` to the domain, and runs every TCK test
through the managed Arquillian adapter with `CONATIA_LLM_PROVIDER=tck`. GlassFish 9 needs JDK 21 or later.

## License

Eclipse Public License v. 2.0
