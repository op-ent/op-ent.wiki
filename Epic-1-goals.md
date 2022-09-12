# Epic 1

## Introduction

The purpose of this document is to establish clear expectations & objectives for the 1st epic.

The main objective at the end of the sprint is to get a functional authentication system, schools management and subjects module.

This means that all those features must be implemented on 3 sides : API, JavaScript client & Dashboard.

Before doing all this, we must setup a proper development environment using [docker](https://docs.adonisjs.com/cookbooks/dockerizing-adonis).

## Features

### Authentication

There is already a POC of authentification and API gateway in the repository.

Here are the basics for user authentification:

- register (anyone, no membership by default so kind of empty account)
- login
- update user profile
- forgot password

If we get more time, we'll try to implement the following features:

- recovery email
- 2FA

We also need to implement a gateway to control API accesses as the system is designed to be open:

- In order to make some calls to the API, the developer must signup first
- He must be granted the developer role (no requirements, just for tracking)
- He must create an api access (token or web, see POC)
- He gets credentials that can be used to access the API

This control is made trough a global middleware.

---

Models with their relationships are defined below:

> TBD

### Schools management

> TBD
>
> - schools table
> - members table

### Subjects module

Before actually developing this module, we need to setup an infrastructure (aka interface, model) for modules.

For instance, dependencies. Example: the subjects module is independent but a grades module requires the subjects module in order to be enabled by a school.