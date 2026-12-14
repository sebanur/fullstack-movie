# 🎬 Fullstack Movie Application

A full-stack movie management application built with **React 19** and **Vanilla Node.js**. The application allows users to browse movies, search by title, explore detailed movie information, and manage movie records through a clean and responsive interface.

## 📌 Project Overview

This project focuses on full-stack development by building a RESTful API without using backend frameworks such as Express.js.

The backend uses Node.js's native `http` module to handle HTTP requests, routing, data validation, and file-based data persistence.

Movie records are stored in a local JSON file, while the React frontend communicates with the backend through Axios.

## ✨ Features

- Browse all available movies
- Search movies by title
- View detailed movie information
- Add new movies through an interactive form
- Delete existing movie records
- Validate incoming data on the server side
- Generate unique movie IDs using `crypto.randomUUID()`
- Handle HTTP requests with native Node.js modules
- Support cross-origin requests (CORS)
- Display loading and error states
- Provide instant feedback with toast notifications

## 🛠️ Technologies & Tools

**Frontend**

- React 19
- Vite
- Tailwind CSS v4
- TanStack React Query
- Axios
- React Router
- React Toastify
- Lucide React

**Backend**

- Node.js
- Native HTTP Module
- File System (`fs`)
- Crypto
- Nodemon

## 🏗️ Application Architecture

The application follows a client-server architecture.

**Frontend**

- Provides the user interface and navigation.
- Manages asynchronous requests using TanStack React Query.
- Communicates with the backend through Axios.
- Handles movie listing, searching, details, and
# fullstack-movie
