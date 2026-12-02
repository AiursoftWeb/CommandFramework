# Aiursoft CommandFramework

<a name="aiursoft-commandframework"></a>

[![MIT licensed](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/AiursoftWeb/commandframework/blob/master/LICENSE)
[![Pipeline stat](https://badge-proxy.aiursoft.com/aiursoft/commandframework/badges/master/pipeline.svg)](https://gitlab.aiursoft.com/aiursoft/commandframework/-/pipelines)
[![Test Coverage](https://badge-proxy.aiursoft.com/aiursoft/commandframework/badges/master/coverage.svg)](https://gitlab.aiursoft.com/aiursoft/commandframework/-/pipelines)
[![S360 compliance](https://s360.aiursoft.com/badge.svg?project=aiursoft%2Fcommandframework)](https://s360.aiursoft.com/SupplyChain?tab=projects&project=aiursoft%2Fcommandframework&scope=baseline&ecosystem=all)
[![NuGet version (Aiursoft.CommandFramework)](https://img.shields.io/nuget/v/Aiursoft.CommandFramework.svg)](https://www.nuget.org/packages/Aiursoft.CommandFramework/)
[![Man hours](https://manhours.aiursoft.com/r/github.com/aiursoftweb/commandframework.svg)](https://manhours.aiursoft.com/r/github.com/aiursoftweb/commandframework.html)

Aiursoft CommandFramework is a framework for building command line tools.

* Auto argument parsing
* Auto help page generation
* Auto version page generation
* Run as service
* Auto dependency injection
* Auto command completion
* Auto logger with `--verbose` option support
* Run as a single command app or a nested command app

With this framework, you can build a modern command line tool with just a few lines of code.

```bash
C:\workspace> ninja.exe

Description:
  Nuget Ninja, a tool for detecting dependencies of .NET projects.

Usage:
  Microsoft.NugetNinja [command] [options]

Options:
  -p, --path <path> (REQUIRED)   Path of the projects to be changed.
  --nuget-server <nuget-server>  If you want to use a customized nuget server instead of the official nuget.org,
  --token <token>                The PAT token which has privilege to access the nuget server.
  -d, --dry-run                  Preview changes without actually making them
  -v, --verbose                  Show detailed log
  -?, -h, --help                 Show help and usage information

Commands:
  all, all-officials  The command to run all officially supported features.
  remove-deprecated   The command to replace all deprecated packages to new packages.
  upgrade-pkg         The command to upgrade all package references to possible latest and avoid conflicts.
  clean-pkg           The command to clean up possible useless package references.
  clean-prj           The command to clean up possible useless project references.
```

## Overview

### What is CommandFramework?

<a name="why-this-project"></a>

Command-line applications are a great way to automate repetitive tasks or even to be your own productivity tool. But building a command-line application in .NET is not easy. You need to parse the arguments, generate help pages, and so on. This project is designed to help you build a command-line application with just a few lines of code.

## Installation

Add the package to your .NET project:

<a name="how-to-install"></a>

Run the following command to install `Aiursoft.CommandFramework` to your project from [nuget.org](https://www.nuget.org/packages/Aiursoft.CommandFramework/):

```bash
dotnet add package Aiursoft.CommandFramework
```

Requires .NET 10 or later.

## Usage

<a name="learn-step-1-how-to-build-an-executable-command-handler"></a>

To get started, create a new .NET console application:

```bash
mkdir LearnCommandFramework
cd LearnCommandFramework
dotnet new console
```

Install the `Aiursoft.CommandFramework` package:

```bash
dotnet add package Aiursoft.CommandFramework
```

In `Aiursoft.CommandFramework`, a command handler is a class that can be executed as a command.

To build an executable command, you can do:

```csharp
using System.CommandLine;
using System.CommandLine.Parsing;
using Aiursoft.CommandFramework;
using Aiursoft.CommandFramework.Framework;
using System;
using System.Threading.Tasks;
using System.Collections.Generic;

public class DownloadHandler : ExecutableCommandHandlerBuilder
{
    public static readonly Option<string> Url =
        new(
            name: "--url",
            aliases: new[] { "-u" })
    {
        Description = "The target url to download.",
        Required = true
    };

    protected override string Name => "download";

    protected override string Description => "Download an HTTP Url.";

    protected override IEnumerable<Option> GetCommandOptions() => new Option[]
    {
        // Configure your options here.
        DownloadHandler.Url
    };

    protected override Task Execute(ParseResult parseResult)
    {
        // Your code entry:
        var url = parseResult.GetValue(DownloadHandler.Url);

        Console.WriteLine($"Downloading file from: {url}...");

        return Task.CompletedTask;
    }
}

// Now you can start your app! Finish your `Program.cs` entry code!
public class Program
{
    public static async Task<int> Main(string[] args)
    {
        return await new SingleCommandApp<DownloadHandler>()
            .WithDefaultOption(DownloadHandler.Url)
            .RunAsync(args);
    }
}
```

The `.WithDefaultOption(DownloadHandler.Url)` is a helper method provided by the framework. It allows users to omit the option name for the most common option. After adding this line, the following two commands are equivalent:

```bash
# Standard command
$ your-downloader.exe --url https://www.aiursoft.com

# Simplified command (enabled by WithDefaultOption)
$ your-downloader.exe https://www.aiursoft.com
```

Build and run you app!

```bash
$ your-downloader.exe --url https://www.aiursoft.com
# outputs:
Downloading file from: https://www.aiursoft.com...
```

### Learn step 2: How to test your command handler?

<a name="learn-step-2-how-to-test-your-command-handler"></a>

It it super simple to test a command handler.

Assuming you are using `Microsoft.VisualStudio.TestTools.UnitTesting`, you can do:

```csharp
using Aiursoft.CommandFramework;
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public class IntegrationTests
{
    private readonly SingleCommandApp<DownloadHandler> _program = new SingleCommandApp<DownloadHandler>()
            .WithDefaultOption(DownloadHandler.Url);

    [TestMethod]
    public async Task InvokeHelp()
    {
        var result = await _program.TestRunAsync(new[] { "--help" });
        Assert.AreEqual(0, result.ProgramReturn);
    }

    [TestMethod]
    public async Task InvokeVersion()
    {
        var result = await _program.TestRunAsync(new[] { "--version" });
        Assert.AreEqual(0, result.ProgramReturn);
    }

    [TestMethod]
    public async Task InvokeUnknown()
    {
        var result = await _program.TestRunAsync(new[] { "--wtf" });
        Assert.AreEqual(1, result.ProgramReturn);
    }

    [TestMethod]
    public async Task InvokeDownload()
    {
        // Test a successful run with the required option and argument
        var result = await _program.TestRunAsync(new[] { "--url", "https://aiursoft.com" });
        Assert.AreEqual(0, result.ProgramReturn);
        Assert.IsTrue(result.StdOut.Contains("Downloading file from: https://aiursoft.com..."));
    }
}
```

Now write you UT, you can follow this practice:

* Prepare some environment
* Run your command handler
* Assert the result
* Clean up the environment

### Learn step 3: Understand single command app and nested command app

<a name="learn-step-3-understand-single-command-app-and-nested-command-app"></a>

In the previous steps, we have learned how to build a single command app. A single command app is a command line tool that only has one command.

This is useful for something with limited function, like:

* Ping tool
* File download tool
* Web server tool

But in more scenarios, we usually need a command line tool with multiple commands. For example, `git` has many commands like `git clone`, `git commit`, `git push`, etc.

A nested command app is a command line tool that has multiple commands. like:

* [Nuget Ninja](https://github.com/AiursoftWeb/nugetninja)

### Learn step 4: How to build a nested command app?

<a name="learn-step-4-how-to-build-a-nested-command-app"></a>

To do that, first you need to build several executable command handlers. And then wrap them with a `NavigationCommandHandlerBuilder`:

```csharp
using Aiursoft.CommandFramework.Framework;
using System.CommandLine;

public class NetworkHandler : NavigationCommandHandlerBuilder
{
    protected override string Name => "network";

    protected override string Description => "Network related commands.";

    protected override CommandHandlerBuilder[] GetSubCommandHandlers()
    {
        return
        [
            // Where the `DownloadHandler` is an executable command handler.
            new DownloadHandler()
        ];
    }
}
```

And it's very similar to build a nested command app:

```csharp
using System.CommandLine;
using Aiursoft.CommandFramework;
using Aiursoft.CommandFramework.Framework;
using Aiursoft.CommandFramework.Models;
using System.Threading.Tasks;

// Program.cs of the nested command app.
public class Program
{
    public static async Task<int> Main(string[] args)
    {
        return await new NestedCommandApp()
            .WithGlobalOptions(CommonOptionsProvider.DryRunOption)
            .WithGlobalOptions(CommonOptionsProvider.VerboseOption)
            .WithFeature(new NetworkHandler())
            .RunAsync(args);
    }
}
```

Note: `CommonOptionsProvider` (used for `.WithGlobalOptions`) is a built-in helper class from the `Aiursoft.CommandFramework.Models` namespace. It provides pre-defined `Option` objects for common parameters like `--dry-run` and `--verbose` to save you from writing boilerplate code. You are also free to define and use your own options.

Now you can try:

```bash
your-app network download --url https://www.aiursoft.com my_file.zip
```

### Learn step 5: How to build a command app with dependency injection?

<a name="learn-step-5-how-to-build-a-command-app-with-dependency-injection"></a>

It's easy to build a command app with dependency injection.

Of course, you need to register your services in your `Startup` class first:

```csharp
using Aiursoft.CommandFramework.Abstracts;
using Microsoft.Extensions.DependencyInjection;
using System.Net.Http;
using System.Threading.Tasks;

namespace Aiursoft.DotDownload.Http;

public class Downloader
{
    private readonly HttpClient _client;

    public Downloader(HttpClient client)
    {
        _client = client;
    }

    public async Task DownloadWithWatchAsync(string url, string savePath, int blockSize, int threads, bool showProgressBar)
    {
        // Your download logic here.
        await Task.CompletedTask; // Sample
    }
}

public class Startup : IStartUp
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddHttpClient(nameof(Downloader)).ConfigurePrimaryHttpMessageHandler(() =>
        {
            return new HttpClientHandler()
            {
                AllowAutoRedirect = true,
            };
        });
        services.AddTransient<Downloader>();
    }
}
```

Then in your `Execute(ParseResult parseResult)` function:

```csharp
using System.CommandLine.Parsing;
using Aiursoft.CommandFramework.Models;
using Aiursoft.CommandFramework.Services;
using Microsoft.Extensions.DependencyInjection;
using System.Threading.Tasks;
// ... other usings

// This code is inside an `ExecutableCommandHandlerBuilder`.

protected override async Task Execute(ParseResult parseResult)
{
  var verbose = parseResult.GetValue(CommonOptionsProvider.VerboseOption);
  var host = ServiceBuilder
            .CreateCommandHostBuilder<Startup>(verbose) // Your own startup class.
            .Build();

  var downloader = host.Services.GetRequiredService<Downloader>(); // Get a service from dependency injection

  string url = parseResult.GetValue(DownloadHandler.Url);
  string savePath = "./file";
  int blockSize = 4096;
  int threads = 4;

  await downloader.DownloadWithWatchAsync(url, savePath, blockSize, threads, showProgressBar: !verbose);
}
```

That's it\!

### Learn step 6: How to build and configure a background service?

<a name="learn-step-6-how-to-build-and-configure-a-background-service"></a>

You can even start a background service in your command line tool\!

To build a background service, you need to implement an `IHostedService`. Here use `ServerMonitor` as an example:

```csharp
using Aiursoft.CommandFramework.Abstracts;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

public class Startup : IStartUp
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddTransient<ServerInitializer>();
        services.AddSingleton<IHostedService, ServerMonitor>();
    }
}

public class ProfileConfig
{
    public string Profile { get; set; }
}

public static class MyOptions
{
    public static readonly System.CommandLine.Option<string> _profile = new("--profile");
}

// In your `ExecutableCommandHandlerBuilder`:
protected override async Task Execute(ParseResult parseResult)
{
    var verbose = parseResult.GetValue(CommonOptionsProvider.VerboseOption);
    var profile = parseResult.GetValue(MyOptions._profile);

    var host = ServiceBuilder
        .CreateCommandHostBuilder<Startup>(verbose)
        .ConfigureServices((hostBuilderContext, services)=>
        {
            // You can configure your services here.
            services.Configure<ProfileConfig>(config =>
            {
                config.Profile = profile;
            });
        })
        .Build();

    await host.StartAsync(); // Now your background service is running!
    await host.WaitForShutdownAsync();
}
```

To read more about how to write an `IHostedService`, please read [this doc](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services) from Microsoft.

### Learn step 7: How to display a progress bar?

<a name="learn-step-7-how-to-display-a-progress-bar"></a>

It's simple. You can use the `ProgressBar` class from `Aiursoft.CommandFramework`:

```csharp
using Aiursoft.CommandFramework.Models;
using System.Threading;

bool showProgress = true;
int tasksLength = 100;
var tasks = new int[tasksLength];

ProgressBar? bar = null;
if (showProgress) bar = new ProgressBar();
var completedTasks = 0;
var totalTasks = tasks.Length;

foreach (var task in tasks)
{
    if (showProgress)
    {
        Interlocked.Increment(ref completedTasks);
        // ReSharper disable once AccessToDisposedClosure
        bar?.Report((double)completedTasks / totalTasks);
    }
    Thread.Sleep(10); // Sample.
}
bar?.Dispose();
```

That's it\! When running, you may see:

```bash
[########################-----------------------]  50%
```

### Learn step 8: Read more examples

<a name="learn-step-8-read-more-examples"></a>

Explore these real projects built with this framework. Some applications combine nested commands with background services; the groups below highlight their main usage.

Single command apps:

* [DotDownload](https://github.com/AiursoftWeb/dotdownload): Download files with configurable parallel connections.
* [Httping](https://github.com/AiursoftWeb/httping): Measure HTTP endpoint response times.
* [Static](https://github.com/AiursoftWeb/static): Serve a local directory over HTTP.

Nested command apps:

* [Dotlang](https://github.com/AiursoftWeb/dotlang): Extract localizable strings and manage translation resources.
* [NiBot](https://github.com/AiursoftWeb/nibot): Find duplicate images and manage image archives.
* [Nuget Ninja](https://github.com/AiursoftWeb/nugetninja): Inspect and maintain .NET project dependencies.
* [Happy Recorder](https://github.com/Anduin2017/HappyRecorder): Track personal activity records and query their history.
* [Parser](https://github.com/Anduin2017/parser): Re-encode and archive videos with FFmpeg subcommands.
* [Apkg](https://github.com/AiursoftWeb/Apkg): Build, test, publish, and manage Debian packages.
* [AlertCenter](https://github.com/AiursoftWeb/AlertCenter): Report CI results and query, create, and resolve incidents.
* [S360](https://github.com/AiursoftWeb/S360): Check project dependencies against supply-chain policies.
* [Kanban](https://github.com/AiursoftWeb/Kanban): Manage boards, columns, cards, and comments.
* [DMS](https://github.com/AiursoftWeb/dms): Manage deployment operations through a CLI and join or run agents through nested commands.
* [EmployeeCenter](https://github.com/AiursoftWeb/EmployeeCenter): Manage company entities, double-entry ledgers, contracts, assets, and employee workflows via nested commands.
* [NetworkTest](https://github.com/AiursoftWeb/NetworkTest): Measure network connection quality.
* [FileLock](https://github.com/AiursoftWeb/FileLock): Encrypt and decrypt files for secure storage.
* [Voyager](https://github.com/AiursoftWeb/Voyager): Create projects from templates and list available templates.
* [AnduinOS Offline Bundles](https://github.com/AiursoftWeb/anduinosofflinebundles): Build, inspect, verify, and publish offline update bundles.

Background services:

* [IPMI Controller](https://github.com/AiursoftWeb/ipmicontroller): Monitor hardware and control fans through IPMI.
* [StatHub](https://github.com/AiursoftWeb/StatHub): Collect server statistics and report them to a StatHub server.

## Configuration

**Command definition**

Declare options, required values, defaults and nested command names in the handler, as shown in Usage. `WithDefaultOption` selects the positional shorthand; it does not remove the required option's validation. The framework supplies help, version and verbose logging options.

**Services and background applications**

Use the dependency-injection and background-service tutorials for host registration and configuration. Configuration belongs to the consuming tool; there is no universal Controller URL, API Key or database configuration supplied by CommandFramework itself.

## Development

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

From the repository root, restore, build and test:

```bash
dotnet restore Aiursoft.CommandFramework.sln
dotnet build Aiursoft.CommandFramework.sln --no-restore
dotnet test Aiursoft.CommandFramework.sln --no-restore
```

Run `./lint.sh` for the existing static checks.

## How to contribute

<a name="how-to-contribute"></a>

There are many ways to contribute to the project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

Even if you have push rights on the repository, you should create a personal fork and create feature branches there when you need them. This keeps the main repository clean and your workflow cruft out of sight.

We're also interested in your feedback on the future of this project. You can submit a suggestion or feature request through the issue tracker. To make this process more effective, we're asking that these include more information to help define them more clearly.

## License

Licensed under the [MIT License](https://github.com/AiursoftWeb/commandframework/blob/master/LICENSE).
