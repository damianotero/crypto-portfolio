# crypto-portfolio

A web app to track the value of a cryptocurrency portfolio: register, add the coins you hold, and see their current price and total balance.

I built it in 2019-2020 as the final project of my Java training. It is kept here as a record of that work: it is no longer deployed or maintained.

## Stack

- Java 11, Spring Boot 2.1, Spring Security, JDBC
- MySQL
- Thymeleaf
- JUnit, Mockito and AssertJ for tests
- Gradle

At the time it ran on AWS EC2 with Travis CI, and read prices from the Cryptowatch REST API.

## Configuration

The database password is read from the `DB_PASSWORD` environment variable. The database URL in `application.properties` points to a server that no longer exists: replace it with your own.

## What I'm doing now

I work with AI agents: [damianotero.com](https://damianotero.com)
