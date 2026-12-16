# goFriend

A cross-platform social app for Android and iOS, built with Xamarin.Forms and C#.

goFriend lets members find each other on a map, see who is online nearby, and chat in real time. It was developed between 2020 and 2021 as a complete mobile product: app, backend API, real-time messaging and cloud services.

## Features

- **Real-time chat** — one-to-one messaging over SignalR, with attachments, message editing and deletion, system messages and a chat list with unread state
- **Map of members** — Google Maps with marker clustering, showing online members and their locations
- **Search and discovery** — find members, browse profiles, view media
- **Notifications** — in-app notification centre and push notifications
- **Sign-in** — Facebook login, Sign in with Apple, and manual account login
- **Accounts** — profile pages and editable basic information
- **Localisation** — English and Vietnamese resources

## Architecture

The solution (`goFriend.sln`) is split into focused projects:

| Project | Role |
| --- | --- |
| `goFriend` | Shared Xamarin.Forms app (netstandard2.1): Views, ViewModels (MVVM), Services |
| `goFriend.Android` | Android head |
| `goFriend.iOS` | iOS head |
| `goFriend.AppleSignIn` | Sign in with Apple integration |
| `goFriend.DataModel` | Shared data model |
| `goFriend.Services` | Shared services |
| `goFriend.WebApi` | Backend Web API |
| `goFriend.MobileAppService` | Azure Mobile App Service backend |
| `goFriend.Functions` | Azure Functions |

Key libraries: Xamarin.Forms 5, Xamarin.Essentials, Microsoft.AspNetCore.SignalR.Client, Newtonsoft.Json, FFImageLoading, Xamarin.Forms.GoogleMaps, Ninject for dependency injection, NLog for logging.

## Status

Last developed in February 2021. Xamarin.Forms has since reached end of life and been replaced by .NET MAUI, so building today requires either the older Xamarin workload or a migration to .NET MAUI. The backend projects target the Azure services of that period and would need their connection settings configured before use.

## Author

David Pham — [github.com/datpq](https://github.com/datpq) · [datpq.github.io](https://datpq.github.io/)

Copyright © 2026 David Pham
