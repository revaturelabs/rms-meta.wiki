# Revature RMS

Revature Resource Management System (RMS) enables Revature management the ability to coordinate training resources. Using the system, managers will be able to create and manage standard user accounts and view up-to-date and historical metadata related to all training resources at a particular training location. Standard users are able to manage the various details related to their assigned resources, such as - but not limited to - submitting work orders, signing in/out loaner laptops, and requesting a room change with attached reasoning. The first few iterations of this project will focus on rooms as the primary training resource.

# Purpose of this repository

This is repository is a meta-repository that can be used to clone all of the other repositories within this organization using `meta`. If you do not have `meta` installed from NPM, you will need to refer to the [Getting Started]() page.

# Architecture

The UI for RMS is written in React with TypeScript and is supported by a microservice ecosystem (MSE) which exposes a RESTful API. This microservice ecosystem is following a **configuration-first** pattern, which means that _all_ services retrieve their configuration from a deployed configuration service. For information on how to deploy this MSE locally, without relying on the deployed configuration service, please see [Deploying Locally]().

# Services

*TBD*