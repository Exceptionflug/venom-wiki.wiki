
# Dependency Injection with Venom

Venom utilizes the powerful [Google Guice](https://github.com/google/guice) library to provide Dependency Injection (DI) capabilities. This allows for cleaner, more modular, and testable code by decoupling component creation and wiring.

Venom automatically sets up a Guice Injector when a `GameContext` is created, scanning predefined packages for components and modules.

## Core Concepts

### 1. `@Singleton`

This annotation marks a class as a component that should be managed by Guice as a singleton. This means only one instance of this class will be created and reused whenever it's requested as a dependency.

-   **Automatic Binding:** Classes annotated with `@Singleton` are automatically bound in Guice's `SINGLETON` scope.
-   **Priority:** You can control the instantiation order using the `priority` attribute. Higher values mean the singleton is created earlier in the process. This is useful if you wish to override some other existing components.

```java
package com.myplugin.services;

import de.exceptionflug.projectvenom.game.aop.Singleton;
import com.google.inject.Inject;

@Singleton
public class MyService {

    private final AnotherService anotherService;

    @Inject
    public MyService(AnotherService anotherService) {
        this.anotherService = anotherService;
        System.out.println("MyService initialized!");
    }

    public void doSomething() {
        anotherService.performAction();
    }
}
```

### 2. `@Module`

This annotation marks a class that implements Guice's `com.google.inject.Module` interface. Venom automatically discovers classes annotated with `@Module` during package scanning and adds them to the Guice injector configuration. This is the standard Guice way to define custom bindings.

```java
package com.myplugin.config;

import com.google.inject.AbstractModule;
import de.exceptionflug.projectvenom.game.aop.Module;
import com.myplugin.services.ApiService;
import com.myplugin.services.ConcreteApiService;

@Module
public class MyPluginGuiceModule extends AbstractModule {

    @Override
    protected void configure() {
        // Example: Bind an interface to its implementation
        bind(ApiService.class).to(ConcreteApiService.class);

        // You can add other custom bindings here
        bind(String.class).annotatedWith(Names.named("ApiKey")).toInstance("your-secret-api-key");
    }
}

// Example interface and implementation
interface ApiService {
    void callApi();
}

@Singleton // Usually implementations are singletons too
@Provides(ApiService.class) // Guice will bind this class instance to the ApiService type
class ConcreteApiService implements ApiService {
    @Inject @Named("ApiKey") private String apiKey; // Example of injecting the binding

    @Override
    public void callApi() {
        System.out.println("Calling API with key: " + apiKey);
    }
}
```

### 3. `@Provides`

Used in conjunction with `@Singleton`. If you annotate a class with `@Singleton` and `@Provides(SomeInterface.class)`, Guice will bind the singleton instance specifically to `SomeInterface.class`. This is useful when your component implements an interface, and you want other classes to depend on the interface rather than the concrete implementation.

```java
package com.myplugin.features;

import de.exceptionflug.projectvenom.game.aop.Provides;
import de.exceptionflug.projectvenom.game.aop.Singleton;
import javax.inject.Inject;

interface Feature {
    void activate();
}

@Singleton
@Provides(Feature.class) // Bind this singleton instance to the Feature interface
class CoolFeature implements Feature {

    @Inject
    public CoolFeature() {
        System.out.println("CoolFeature initialized!");
    }

    @Override
    public void activate() {
        System.out.println("CoolFeature activated!");
    }
}

@Singleton
class FeatureManager {
    private final Feature feature;

    @Inject
    public FeatureManager(Feature feature) { // Injects the CoolFeature instance
        this.feature = feature;
    }

    public void enableFeatures() {
        feature.activate();
    }
}
```

### 4. `SingletonInterceptor<T>`

This interface allows you to perform actions on singleton instances *after* they have been created by Guice but before they are used elsewhere. Venom uses this internally for automatic registration mechanisms.

-   `intercept(T obj)`: The method where you perform actions on the singleton instance (`obj`).
-   `type()`: Specifies the class or interface type that this interceptor should target.

Venom includes built-in interceptors, such as:

-   **`EventListenerInterceptor`**: Automatically registers any singleton that implements `org.bukkit.event.Listener` with Bukkit's `PluginManager`.
-   **`CommandExecutorInterceptor`**: Automatically registers any singleton annotated with `@SpigotCommand` as a Bukkit command.
-   **`TranslatorInterceptor`**: Automatically registers Kyori Adventure Translators at the GlobalTranslator.

You can also create your own interceptors if needed, although this is less common for plugin developers.

```java
package com.myplugin.listeners;

import de.exceptionflug.projectvenom.game.aop.Singleton;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

@Singleton // Mark as Singleton
public class PlayerJoinListener implements Listener { // Implement Listener

    // No need for @Inject constructor if default constructor is fine

    // Venom's EventListenerInterceptor automatically registers this listener
    // because it's a Singleton and implements Listener.

    @EventHandler
    public void onPlayerJoin(PlayerJoinEvent event) {
        event.getPlayer().sendMessage("Welcome! This message is from an auto-registered listener!");
    }
}
```

### 5. `@SpigotCommand`

This annotation is used on classes that implement `org.bukkit.command.CommandExecutor`. It signals Venom's `CommandExecutorInterceptor` to automatically register the command with Bukkit.

-   `name()`: The name of the command (e.g., "start").
-   `tabCompleter()`: Optionally specify a `TabCompleter` class for the command.

**Important**: You still have to manually add your command to the `plugin.yml` file. Otherwise an exception will occur.

```java
package com.myplugin.commands;

import de.exceptionflug.projectvenom.game.aop.Singleton;
import de.exceptionflug.projectvenom.game.aop.command.SpigotCommand;
import de.exceptionflug.projectvenom.game.GameContext;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import javax.inject.Inject;

@Singleton // Mark as Singleton
@SpigotCommand(name = "mycommand") // Configure for automatic registration
public class MyCommandExecutor implements CommandExecutor {

    private final GameContext gameContext;

    @Inject // Inject dependencies like GameContext
    public MyCommandExecutor(GameContext gameContext) {
        this.gameContext = gameContext;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        sender.sendMessage("My command executed! Current phase: " + gameContext.phase().getClass().getSimpleName());
        return true;
    }
}
```

## How it Works (Behind the Scenes)

1.  **`GameContext` Creation:** When you build a `GameContext` (usually via `GameContextBuilder`), the `GuiceInstaller` is invoked.
2.  **Package Scanning:** Venom scans a set of base packages using the `Reflections` library. These packages include:
    * `de.exceptionflug.projectvenom`
    * `net.thevace.venom`
    * Your plugin's main package (e.g., `com.myplugin`)
    * Any additional packages specified in the `GameContextBuilder`.
3.  **Discovery:** It looks for classes annotated with `@Singleton` and `@Module`.
4.  **Module Configuration:** Discovered `@Module` classes and the default `GameInjectModule` (which binds `GameContext`, `DisplayProvider`, etc.) are prepared. `@Singleton` classes are configured for binding (using `@Provides` if present).
5.  **Injector Creation:** `Guice.createInjector(...)` is called with all collected modules.
6.  **Singleton Instantiation:** Guice creates instances of all `@Singleton` classes, respecting `priority` and injecting dependencies (`@Inject`).
7.  **Interceptor Execution:** Venom iterates through its registered `SingletonInterceptor`s (like `EventListenerInterceptor`, `CommandExecutorInterceptor`). If a newly created singleton matches the interceptor's `type()`, its `intercept()` method is called (e.g., registering the listener or command).
