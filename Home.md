# Dokevi-Network
> The Dokevi-Network helps you make c++ network game client and server easier.

![version](https://img.shields.io/badge/alpha-v1.0.0-blue.svg)
![language](https://img.shields.io/badge/language-c%2B%2B-green.svg)
![platform](https://img.shields.io/badge/platform-windows-brightgreen.svg)

The Dokevi-Network includes many utils like network(client/server/packet), structure, os(thread/exception/log), interface.
The Dokevi-Network based on windows-platform. Because this project uses powerful-network function like iocp. This library provides multi-thread iocp based tcp server and independence tcp-client. And then, It helps you to use some utils as structures and interfaces easier.

This project include spdlog library. (MIT License Open Source Library)
> https://github.com/gabime/spdlog

## Features

+ Provide windows-iocp based multi-connections tcp server. (React Type Server)
+ Provide independece abstract network client.
+ Provide some utils as structures and interfaces.
+ Provide tiny and simple c++ network game framework.
+ Logs, dumps and records make it easy to find bugs.

# Wiki Subjects

This wiki page provides informations about Dokevi-Network subjects. You can learn to use this library. It is so easy and powerful. The subjects indexs is same as next.

## About Basic

> The Basic section introduces using library basic guide and config file informations.

- Basic guide
- Config file (= ini files) informations

## About Network

> The network section introduces how to work iocp threads and use packets.

- TCPSocket And PacketSelector
- DokeviServer
- IndependentNetworkClient

## About Record

> The record section introduces how to create report and minidump when server is dead. Also, You can get how to write log using LogManager.

- StackTracer And LockStackTracer
- DokeviException (Minidump and Crash-Report)
- LogManager

## About Thread

> The thread section includes lock model informations(read-write lock, multi-depth lock, instance lock) and ThreadManager.

- SyncSection
- ThreadManager

## Utils

> The utils section includes various convenience functions.

- ISingleton
- ProgressLock
- RandGenerator