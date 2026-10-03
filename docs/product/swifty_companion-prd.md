# Swifty Companion Product Requirements Document

## Summary

This project aims to introduce you to mobile application development.

## Introduction

In this project, you will discover how to develop a mobile application. The aim is to build an application that retrieves information about 42 students using the 42 API.

An API (Application Programming Interface) is a set of routines, protocols, and tools for building software applications. APIs often take the form of a library that includes specifications for routines, data structures, object classes, and variables. In other cases, notably SOAP and REST services, an API is a specification of remote calls exposed to API consumers.

## Goals

This project aims to familiarize you with:

- A mobile programming language, such as Dart, Swift, Kotlin, or Java
- An IDE of your choice (Android Studio is one option)
- Mobile frameworks, such as Flutter
- The 42 API

## General Instructions

- This project will be evaluated only by humans.
- You may use any mobile language. Keep in mind that you must use the latest version of the IDE available on your school's computers.
- You may use any compatible frameworks and libraries, provided you can justify their use during your defense. Be smart!
- This project must use the latest available version of the 42 API.
- Remember that your choices can make you more attractive in the job market.

> [!IMPORTANT]
> For security reasons, all credentials, API keys, environment variables, and similar sensitive information must be saved locally in a `.env` file and ignored by Git. Publicly stored credentials will result in immediate failure of the project.

## Project Requirements

### Mandatory Requirements

To validate the mandatory part of the project, you must meet the following criteria:

- The app must have at least two views.
- The app must handle all error cases, including a login not being found and network errors.
- If the login exists, the second view must display its information.
- The app must display the user's profile picture and at least four user details, such as:
  - Login
  - Email
  - Mobile number
  - Level
  - Location
  - Wallet
  - Evaluations
- The app must display the user's skills, including each skill's level and percentage.
- The app must display the projects the user has completed, including failed projects.
- The app must allow navigation back to the first view.
- The app must use a flexible or modern layout technique, such as layout constraints, to display the user interface correctly across different screen sizes and mobile platforms.
- Do not create a token for each query. Refer to the OAuth2 documentation.
- You must use intra OAuth2.

> [!NOTE]
> Due to data privacy concerns and relevant laws in certain countries, it may be necessary to refrain from disclosing certain information.

### Bonus Requirement

- Recreate the token when it expires. If the token expires, the application must refresh it and continue to work properly in all cases.

> [!IMPORTANT]
> The bonus part will be assessed only if the mandatory part is perfect. This means that every mandatory requirement must be fully implemented and work without any malfunctions. If any mandatory requirement is unfulfilled, the bonus part will not be evaluated.
