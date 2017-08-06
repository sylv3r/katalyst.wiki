Building a project in Elixir is made really easy by the excellent documentation provided and all the resources on the web. However their's some tricks I found here and there I think could be useful to regroup here, as a first aid kit or a cheat sheet.

## Create a new project

### Standalone

```shell
mix new app --module App
```

### Umbrella

```shell
mix new app --module App --umbrella
```

To add sub-app inside an umbrella, don't forget to run the mix command inside the `app/` folder so the `mix.exs` file will be properly set

```shell
cd apps/
mix new subapp --module SubApp
```

### creation options

It's possible to automatically initialize the project with a supervisor tree

```shell
mix new app --module App --sup
```

## Install external dependencies

The [documentation](https://elixir-lang.org/getting-started/mix-otp/dependencies-and-umbrella-apps.html#external-dependencies) is very easy to follow to add external or internal dependencies to a project, but it doesn't explain how to actually find and set the right dependency version for external dependencies.

Elixir uses `hex`, the package manager for Erlang VM to manage its dependencies. Unfortunately unlike `npm` it doesn't update automagically its `mix.exs` with an install command like `npm install --save`.

Here a quick workaround I found is to find the right package/version manually

**1/ Install hex if not already done**
```shell
mix local.hex
```

**2/ Search for the package**
```shell
mix hex.search plug
```

> output

```
Package                          Version       URL
plug                             1.4.3         https://hex.pm/packages/plug
cors_plug                        1.4.0         https://hex.pm/packages/cors_plug
bypass                           0.8.1         https://hex.pm/packages/bypass
corsica                          1.0.0         https://hex.pm/packages/corsica
honeybadger                      0.6.3         https://hex.pm/packages/honeybadger
[...]
```

**3/ add manually in your `mix.exs` inside the `deps` method as usual**
```elixir
      {:plug, "~> 1.4.3"},
```