# QuaseJS

[Documentation](/docs) | [Install](#installation)

The purpose of QuaseJS is to include various packages, smaller ones or bigger ones, that are useful for different tasks and that make the lives of JavaScript developers easier.

## Goals

- Have simple API's that are easy to learn and to build on top
- Let you use only what you want and make it work side-by-side with other libraries
- Be easy to install
- Be modular
- Be able to use multiple modules together
- Make it work in both nodejs and browser
- Fast and low-memory consumer
- Don't "reinvent the wheel" :smile:

If you think I've failed to follow these goals, feel free to file an issue describing exactly what you think should be changed. Thanks!

## :construction: This is a work in progress. Some modules listed here are not yet fully implemented. :construction:

## Features and available modules

**Builder**

It's a bundler with easy configuration and good performance.

**EventEmitter**

An implementation of NodeJS's `events` module that also works on the browser.

**FS**

Wrappers around the functions from the Node's FS module and other additional tools to make your life easier.

Uses promises.

**Iterable and AsyncIterable**

Tools to work with iterables (objects that follow the [iterable protocol](https://developer.mozilla.org/pt-PT/docs/Web/JavaScript/Reference/Iteration_protocols)).

**Observable**

An implementation of the Observable proposal and some other features.

**Pathname**

Allows you to resolve, normalize and match pathnames.

**Promise**

A complete Promise polyfill.

It also emits `unhandledRejection/rejectionHandled` events on NodeJS and `unhandledrejection/rejectionhandled` events on the Browser.

**Router/BrowserRouter**

For creating routers in NodeJS or in the browser with the History API.

**Unit**

A unit testing library.

**Utilities**

Includes a lot of useful functions: assign, keys, isEqual, isObject, etc...

**Structures**

Includes a lot of different structures, mutable or immutable ones.

**View**

- Create user interfaces with declarative templates.
- Makes use of the Custom Elements and Shadow Root specs.
- Implements one-way data flow.
- Has a compiler that removes the need for a diffing algorithm.

## Installation

````
npm install @quase/PACKAGE
````

## FAQ

**What name is that?**

`Quase` means `almost` in portuguese. The idea came because I wanted this to include "almost everything" :smile:

**One more framework?!**

I would not call this a framework, I suppose.

This is just a project with many modules that end up being reused in various places, so I thought it would be easier to have them in just one repository. :smile:

**Why implement things that already exist?**

I'm building this to learn and also to use it personally. I also imagined that this could be in some way useful for other people.

Maybe some of these concepts already exist but, sometimes, I want something a little different, so I ended up doing my own implementation.

I will try to keep this project modular and reuse other modules that already exist as much as possible.
