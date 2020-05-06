Welcome to the oneboard-api wiki!

Oneboard strives to be a collection of components required by various IoT services today. It is designed to give the user a selection of services from which one may choose a subset, each of which can work independently.

# Oneboard API
The oneboard-api repository is a [NestJS](https://nestjs.com/) application that provides a REST API for sophisticated metadata operations. The core of this metadata schema is a universal location descriptor mechanism that allows one to express the layout of any room, floor, building, locality or city. It supports creation of abstract and overlapping hierarchies which reflects the true nature of physical locations in reality.

# Structure
The application has been split into several modules in accordance with NestJS principles. Each module is dealt with in detail in its own page:
- [Auth](Auth-module)