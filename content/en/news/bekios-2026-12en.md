---
title: "Sequential Decision-Making Under Uncertainty: Application to Server Replacement in M/M/1 Queue with Fatigue-Induced Failures"

description: "Research Seminar by Konstantinos Bekios"

news_kind: "event"
category: "research_talk"

date: 2026-12-07
event_date: 2026-12-11T13:00:00

presenter: "Konstantinos Bekios"
affiliation: |
   PhD Student, Department of Mathematics NKUA 

attendance: "in_person"
venue: "Centaur, Room B Computer Lab"
online_url: ""

event_link: ""

draft: false

social_publish: true
---

Abstract

The purpose of this presentation is, first, to provide an introduction to sequential
decision-making under uncertainty—through Multi-Armed Bandit (MAB) problems and
Markov Decision Processes (MDPs)—and, second, to apply these concepts to a service
system with random failures. We first present the MAB framework, covering both
independent and dependent arm settings, and define regret as the fundamental measure
of a policy's suboptimality relative to an oracle, along with its theoretical asymptotic lower
bounds. Through simulations, we compare different policies, highlighting the behavior of
cumulative and average regret over time. Furthermore, we present infinite-horizon MDPs,
and extend this framework to MDPs with unknown transition rates, presenting the
corresponding definition of regret and the asymptotic lower bounds.

Βased on the above, we proceed to the main subject of this presentation: a service
system where server performance does not remain constant over time, but degrades
gradually. As time passes, the server becomes progressively slower and increasingly prone
to failures. This introduces a significant practical challenge: how do we efficiently manage,
under a cost structure, a system whose quality declines the longer it operates? What is the
optimal time to replace a server, and when is it better to retain the existing one? In this
study, we examine this exact dynamic deterioration under both complete and incomplete
information settings. We prove that under full information, the optimal operation of the
system has a threshold structure, and through a proposed adaptive policy, we aim to
balance exploration and exploitation under incomplete information. After constructing an
adaptive policy, we evaluate it both theoretically, by deriving a regret upper bound, and
empirically, through simulations. In particular, we prove that the proposed policy is rate-
optimal, meaning it achieves the minimum possible regret growth rate, which we also
establish theoretically.
