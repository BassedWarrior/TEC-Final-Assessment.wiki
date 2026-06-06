# TEC-Final-Assessment

Welcome to the TEC-Final-Assessment wiki!

This wiki is meant to serve as documentation for:

- What the project is about
- Wow the project works
- How it's organized

And any technical details required to understand the project.

## Overview

The project is a web deployment of a Machine Learning (ML) model trained to predict the outcome of a baseball at-bat, based on data from Major League Baseball (MLB), in order to predict the probability that, given two rosters from different MLB teams, one wins over the other.

By using successive at-bat simulations to simulate an entire match, using Monte Carlo to simulate the same match multiple times, and taking the spread of the outcomes to determine the probability that any given team wins the match up.

## Deployment

The project is meant to be deployed in the private cloud provided by the Computer Engineering department at TEC de Monterrey Campus Santa Fe for this project, and will therefore only be accessible from within the premises of the campus.

The project is meant to have its own LAN infrastructure, which is shared with two other projects, such as a single Router, and a PC meant to host the ML model, with the frontend, backend, DB and any other components are hosted as instances of the private cloud.

## Organization

The project hosts a web app meant to serve the dashboards with the Monte Carlo simulation results, an option to simulate any given match up in real time, keep a history of simulated matches and the obtained outcomes, as well as a dashboard to visualize the stats of the players that the model is using in order to be able to simulate the match ups.