---
publishDate: 2026-12-04T12:50:00.000Z
title: 'Why I tested browser pause and link revocation separately'
excerpt: 'One hosted Chrome and two connection links showed how a pause can end live sockets while preserving access, and how revocation changes only one link.'
image: '~/assets/images/browser-pause-and-link-revocation.png'
author: Zuch Huang
category: build-log
tags:
  - browser-automation
  - testing
  - chrome
  - guest-builder
---

A remote browser has at least three things a client cares about. There is the running Chrome process, the connection URL and the socket the client already opened. I wanted a test of what happens to each one when an operator pauses the browser or revokes a link.

I maintain Cloudbrowser, the hosted Chrome service I tested. The fixture used one disposable browser, two authenticated Chrome DevTools Protocol links and invented page state. Outbound website access was disabled. AI assisted with the test and this write-up.

## Start with two links to the same browser

I called the links A and B so the test could distinguish browser-wide changes from changes to a single connection. The process used Playwright 1.65.2 from Node and a cloud Chrome 158 instance. Both links could control that one browser within the test account.

I opened A and wrote a persistent test cookie into Chrome's default profile. I used an invented origin and a fixed value, `profile-saved`. The cookie was a marker for profile data on disk. Chrome reading it later would tell me whether that specific saved value came back. Site login expiry and unfinished pages need their own checks before reuse.

The Playwright process received both connection URLs through environment variables. I kept the URLs out of the output, since either one granted control over the test browser. The [public connection guide](https://cloudbrowser.tv/docs/connections#reconnect) describes the endpoint and its lifecycle.

## Pause the browser and attempt a new connection

The first test paused Chrome while A still had a live socket. I checked three things in order.

1. The existing A client observed a disconnect.
2. A new client using the same URL could not connect while the browser was paused.
3. The management CLI still reported the browser as paused after that attempt.

That last read matters. Even if the connection attempt fails, a service could have started an asynchronous resume in the background. Checking lifecycle state catches a different class of problem from checking whether the WebSocket opened.

I then resumed the browser through the management CLI. A fresh Playwright client connected using exactly the same A URL. The default profile still held the test cookie. I had stopped one runtime and started another while keeping the link and the saved profile.

For a real automation job, the connection after resume needs a fresh look at the browser. I would locate the page again using its URL and visible state, then make a separate check for any prior form submission before retrying it.

## Revoke A while B is still connected

For the second test, I connected A and B to the resumed browser. From B I opened a synthetic tab with a distinct title. This gave me a quick read through B that would fail if the other operation closed Chrome or disrupted my session.

I revoked A while it was connected. Its live socket ended, and a fresh connection using A was rejected. The already-open B client could still read the synthetic title. A separate new B client could also reconnect and find the same tab.

Those two B checks are different. The existing client can detect a disruption to other work in flight. The fresh client can detect a persistent permission change affecting the wrong link. Running both let me distinguish an access change for A from a change to the browser that A and B shared.

| Operation                               | Open connection     | New connection using A | B                                         |
| --------------------------------------- | ------------------- | ---------------------- | ----------------------------------------- |
| Pause Chrome                            | A disconnects       | Fails while paused     | Browser-wide pause                        |
| Resume Chrome                           | Open a fresh socket | Same A URL works       | Link still usable                         |
| Revoke A while both links are connected | A disconnects       | Fails after revocation | Existing client and fresh connection work |

## How I would turn this into a regression check

The simplest fixture has one owner, one disposable browser and two named links. Save a synthetic marker in the profile and start by checking it exists. Keep one connection open while you call the lifecycle operation, then check both that socket and a new connection made after the operation returns.

I would give network and lifecycle steps independent time limits. A test that waits for a socket forever makes it hard to tell whether Chrome stalled, the gateway rejected access or the client lost a notification. I would also collect the management status before and after attempts to connect while paused. The expected rejection is useful, and that status is the evidence that the browser stayed paused.

For revocation, I would keep the second link as a control and use a disposable page title as its check. If I only tested that A was rejected, deleting the whole browser would pass. Checking B makes that mistake visible.

The results cover one browser I controlled and a cookie I created. Sign-in to an external site and continuation of an in-flight form need separate checks. I deleted the test browser after the checks. If you are validating a similar service, use a fixture with a marker that makes sense for your workload and keep both the positive and negative connection checks.
