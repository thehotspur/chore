# Chore

[![Package Version](https://img.shields.io/hexpm/v/chore?style=for-the-badge&color=75618E)](https://hex.pm/packages/chore)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fchore.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://chore.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/thehotspur/chore/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/thehotspur/chore/actions/workflows/test.yml)

A durable job queue for Pooka. Jobs wait in a SQLite file until they are
due, run once per ID, and are retried when they fail or their worker dies.
A supervised OTP worker runs them, beside a web server or on its own.

## Installation

```sh
pooka add chore
```

## Usage

```pooka
module main

import chore
import pooka/file
import pooka/otp
import pooka/otp/supervisor
import pooka/time

main() {
  // Start from nothing, so the example can run again.
  let _ = file.delete("jobs.sqlite3")
  let queue = chore.Store("jobs.sqlite3")
  let assert Ok(Nil) = chore.initialize(queue)

  let worker = chore.worker("mailer", queue, [], fn(job: chore.Job) {
    echo job.kind + ": " + job.payload
    Ok(Nil)
  })
  let assert Ok(running) = supervisor.start(
    supervisor.spec(supervisor.Strategy.OneForOne, [worker])
  )

  // Queued once, however often this runs.
  let welcome = chore.Job("welcome:ada", "email", "ada@example.com")
  let _ = chore.enqueue(queue, welcome, time.now().milliseconds, 3)
  otp.sleep(500)
  supervisor.shutdown(running)
}
```

Recurring jobs, retries, leases and retention are described in the module
documentation.

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
