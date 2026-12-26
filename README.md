# Zero Hunger

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

A mobile app prototype for the UN goal of *Zero Hunger*. It lets people offer donations, get guidance on starting or improving a business, and organise workshops.

*SLIIT group project, 2022. This is a fork of the [team repository](https://github.com/UEEProject/zerohunger).*

## Features

| Area | App screens | API |
|---|---|---|
| **Donations** | Cash and item donation forms | Cash donations |
| **Business guidance** | Start a business (3 steps) and business help forms | Controllers written, routes not yet connected |
| **Workshops** | Add a workshop and add a workshop category | Workshop categories |
| **Subsidies** | None yet | Subsidy requests |

**Current state:** the screens and the API were built side by side and are not connected yet. The forms validate input and move between screens, but do not save to the database. Sign-in checks only that the fields are filled in.

## Screenshots

| Welcome | Donations | Add a workshop | Add a workshop category |
|---|---|---|---|
| <img src="docs/images/welcome.png" width="200" alt="Welcome screen with a Get Started button"> | <img src="docs/images/donations.png" width="200" alt="Donation screen with cash and item options"> | <img src="docs/images/add-workshop.png" width="200" alt="Workshop form with name, category, description and video"> | <img src="docs/images/add-workshop-category.png" width="200" alt="Workshop category form with code, name and image"> |

The workshop screens are not linked from the menu yet.

## Tech stack

- **Mobile:** React Native 0.70, React Navigation, NativeBase
- **Backend:** Node.js, Express, Mongoose
- **Database:** MongoDB

## Project structure

```
backend/     Express API: routes, controllers, models
frontend/    React Native app: src/screens and src/navigation
```

## Getting started

You need Node.js 16, a MongoDB database and the [React Native Android environment](https://reactnative.dev/docs/environment-setup).

### 1. Backend

Copy `backend/.env.example` to `backend/.env` and set your own values:

```env
MONGODB_URL=mongodb://localhost:27017/zerohunger
PORT=8070
```

```bash
cd backend
npm install
npm run dev
```

### 2. Mobile app

Build with JDK 11. `react-native-image-picker` and `react-native-sweet-alert` are pinned to versions that work with React Native 0.70 and Android SDK 31, so keep them when you update packages.

```bash
cd frontend
npm install
npm run android
```

## API

| Method and path | Purpose |
|---|---|
| `POST /cash/add`, `GET /cash` | Add and list cash donations |
| `POST /subsidy/add`, `GET /subsidy`, `PUT /subsidy/:id` | Add, list and update subsidy requests |
| `POST /category/add`, `GET /category`, `GET /category/item/:id` | Add, list and view workshop categories |

## Team

Main areas, based on the commit history:

| Member | Main area |
|---|---|
| Ishan Nadeera | App setup, donation, guidance and workshop screens |
| Pulasthi Tharaka | Workshop category screen and API |
| Hirosh Koshila | Business guidance API |
| Dimagi Perera | Cash donation and subsidy API |
