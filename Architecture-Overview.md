# Architecture overview

The Android clients are built around a shared foundation and platform-specific application experiences. They use Kotlin and Java, Jetpack Compose for the interface, and Android Media3 / ExoPlayer for video playback.

The product is organized as multiple modules: a mobile client, an Android TV client, kids experiences on each platform, and a shared core. The shared foundation covers the Jetpack Compose UI, application and domain logic, repositories and data sources, Media3 playback, and local persistence and preferences.

The organization follows MVVM and Clean Architecture principles. This page is a high-level product view for portfolio purposes, not an exact source-code or deployment diagram.

```mermaid
flowchart TB
    User[Viewer]
    subgraph Clients[Android Applications]
        Mobile[RonakFilm Mobile]
        TV[RonakFilm TV]
        Kids[RonakFilm Kids]
        KidsTV[RonakFilm Kids TV]
    end

    subgraph Shared[Shared Android Foundation]
        UI[Jetpack Compose UI]
        Domain[Application and Domain Logic]
        Data[Repositories and Data Sources]
        Media[Media3 Playback]
        Local[Local Persistence and Preferences]
    end

    Services[RonakFilm Platform Services]

    User --> Clients
    Clients --> UI
    UI --> Domain
    Domain --> Data
    Domain --> Media
    Domain --> Local
    Data <--> Services
```
