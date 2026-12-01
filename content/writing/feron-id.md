+++
title = "Why I’m building Feron ID"
description = "From a sign-in button to a co-op for portable identity"
template = "case-study.html"
weight = 2

[extra]
product = "Feron ID"
disciplines = "Digital identity · Cooperative governance"
role = "Founder"
status = "Early-stage"
category = "project story"
+++

A couple of years ago I wanted to build a Kagi for sign-in. You’d pay a few bucks a month and get another option in the “Sign in with…” menu. It would be run independently of the big tech companies, and the subscription would pay for the service so it didn’t have to make money off your data.

While I was looking into how to build it, I found SIOPv2, which lets a wallet act as the sign-in provider. That sent me down the self-sovereign identity rabbit hole. I built a proof of concept for an identity and access management system. It got me a job at Spruce ID, where I kept coming back to the same question: who do you have to trust to use a decentralized identifier?

<figure class="case-study-media">
  <a href="/images/feron-sign-in.svg" target="_blank" rel="noopener" aria-label="Open the sign-in illustration at full size">
    <img src="/images/feron-sign-in.svg" width="1100" height="460" alt="A browser with a Sign in with… menu leads to a wallet, tracing the idea from a paid login provider to wallet-based sign-in.">
  </a>
  <figcaption>Looking for another way to sign in led me to wallets and self-sovereign identity.</figcaption>
</figure>

## What Anchor does

I wanted to build a decentralized identifier, or DID, without tying it to a token. An identifier can stay the same for years, but the keys and devices allowed to act for it can change. If you revoke a device key, two apps looking up your DID should have a way to agree that the device is no longer authorized.

That’s what Anchor is for. It’s a shared ledger of signed changes to identities. Validators agree on the order of those changes, and Anchor checks that each one was authorized before applying it. When an app looks up a DID, the node can send back the current state and a proof the app can check against a record signed by the validators it trusts.

<figure class="case-study-media">
  <a href="/images/feron-device-verification.svg" target="_blank" rel="noopener" aria-label="Open the device verification illustration at full size">
    <img src="/images/feron-device-verification.svg" width="1100" height="460" alt="You sign a change to revoke a device. Anchor records the change, and an app verifies that the device is no longer authorized." loading="lazy">
  </a>
  <figcaption>Anchor gives apps a shared record they can verify for themselves.</figcaption>
</figure>

The [local demo](https://github.com/feron-id/anchor/blob/HEAD/crates/demo/README.md) walks through creating an identity, authorizing a device, and verifying the result.

## Who’s going to run it?

Using an existing ledger would mean inheriting its rules for who gets to validate. I wanted that decision to belong to the Feron ID co-op. Anyone can run an Anchor node, and under my proposal, co-op members would elect the organizations that validate the ledger.

There’s still the question of who will want to do that work. There are no token rewards for running a validator. My hope is that other co-ops and public-interest organizations will see portable identity as something worth maintaining together. Finding out whether they do is part of starting the co-op.

## Just give ’em the kit

I’m working on an issuance platform now, and I want to build a mobile wallet and a verifier app. Here’s one thing I’d like those tools to make possible.

Imagine you’ve been approved to pick up an emergency supply kit after a flood. At the counter, you show that you’re eligible for a kit. The person handing it over doesn’t need your name, the details of what happened to you, or a way to connect this pickup to visits you’ve made to other aid organizations. Ideally, they don’t even need to know who approved you.

<figure class="case-study-media">
  <a href="/images/feron-aid-pickup.svg" target="_blank" rel="noopener" aria-label="Open the aid pickup illustration at full size">
    <img src="/images/feron-aid-pickup.svg" width="1100" height="460" alt="At a relief counter, a person shares proof of eligibility from a phone. The attendant sees ‘Eligible for a supply kit’ and hands over the kit." loading="lazy">
  </a>
  <figcaption>The pickup I’d like to make possible, where the site needs only an answer about eligibility.</figcaption>
</figure>

If people can already walk up and get what they need, please don’t add Feron ID to that process. I want to replace checks that ask people to give up more privacy than they should have to. If all you need to know is whether someone’s eligible, just give ’em the kit.

I’m looking for four people to help found the Feron ID co-op. I’m open to better ideas for how we choose who validates on Anchor. I’d love to hear from people who’ve seen identity checks make it harder to get help and want to build something better.

If you’d like to help shape Feron ID into something that serves people and communities, [come talk to me](https://github.com/feron-id/governance/blob/HEAD/JOIN.md).
