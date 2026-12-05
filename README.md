<div align="center">

# Proxima

**Keep track of your team's projects: budget, duration, manager and developers.**

The React frontend of Proxima. Sign up, add projects with their tech, budget, duration, manager and team size, and edit or remove them as they change. Each account sees only its own projects.

![React](https://img.shields.io/badge/React-18-1a1b26?style=for-the-badge&logo=react&logoColor=7dcfff&labelColor=292e42) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-1a1b26?style=for-the-badge&logo=tailwindcss&logoColor=7dcfff&labelColor=292e42) ![React Router](https://img.shields.io/badge/React_Router-6-1a1b26?style=for-the-badge&logo=reactrouter&logoColor=f7768e&labelColor=292e42)

<sub>Part of **Proxima** &nbsp;·&nbsp; **frontend** (this repo) &nbsp;·&nbsp; [backend](https://github.com/sami999khan999/proxima-backend)</sub>

[**Live demo**](https://proxima-client.vercel.app) &nbsp;·&nbsp; [**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">A project list that's yours.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>Sign up and in</b><br><sub>Email and a strong password; a token keeps you signed in.</sub></td>
    <td width="33%" align="center" valign="top"><b>Add projects</b><br><sub>Title, tech, budget, duration, manager and how many developers.</sub></td>
    <td width="33%" align="center" valign="top"><b>Edit and remove</b><br><sub>Change a project in the same form, or delete it, and see when it was added.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Run the <a href="https://github.com/sami999khan999/proxima-backend">backend</a> first, then this.</p>

```sh
git clone https://github.com/sami999khan999/proxima-frontend.git
cd proxima-frontend
npm install
# point REACT_APP_BASE_URL in .env at the backend
npm start            # http://localhost:3000
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">The commands, and where things are.</p>

```sh
npm start          # dev server
npm run build      # production build
```

```
src/pages/         home, login, sign-up
src/components/    navbar, project card, project form, footer
src/context/       the signed-in user and the projects
src/hooks/         login, sign-up, logout
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Proxima</h3>
<p align="center"><a href="#proxima">Back to top</a> &nbsp;·&nbsp; <a href="https://proxima-client.vercel.app">Live demo</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/proxima-backend">The backend</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>
