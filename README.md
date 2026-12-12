# 42 Berlin — Common Core ✅

![42 Berlin](https://img.shields.io/badge/School-42_Berlin-black?style=for-the-badge&logo=42)
![Language](https://img.shields.io/badge/Language-C_%2F_C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B)
![Status](https://img.shields.io/badge/Status-Common_Core_Completed-success?style=for-the-badge)
![Graduated](https://img.shields.io/badge/42-Graduated-gold?style=for-the-badge)

## 👋 About

Completed **Common Core** curriculum (Ranks 0–6) at **42 Berlin** — a peer-to-peer coding school with no teachers or classes, focused on building computer science fundamentals from scratch: C, algorithms, graphics, Unix systems, OOP, DevOps, and full-stack web development.

> 💡 **Note:** Larger and team projects live in separate repositories and are linked in the table and highlights below.

---

## 🗺️ Curriculum Progress

| Rank | Project | Description | Stack | Status |
|:---:|:---|:---|:---:|:---:|
| **0** | **[Libft](./Rank0/Libft)** | Custom C standard library implementation. | C, Makefile | ✅ |
| **1** | **[ft_printf](./Rank1/printf)** | `printf` recreation using variadic arguments. | C | ✅ |
| **1** | **[get_next_line](./Rank1/get_next_line)** | Line-by-line file descriptor reader with static variables. | C | ✅ |
| **1** | **Born2beroot** | Hardened Debian server setup (LVM, SSH, UFW). | Bash, VM | ✅ |
| **2** | **[push_swap](./Rank2/push_swap)** | Stack sorting with minimal operations. | C, Algos | ✅ |
| **2** | **[so_long](./Rank2/so_long)** | 2D tile-based game with textures and events. | C, MiniLibX | ✅ |
| **2** | **[pipex](./Rank2/pipex)** | Unix pipe (`\|`) and redirection simulation. | C, Unix | ✅ |
| **3** | **[minishell](https://github.com/Kopfdreher/minishell)** | Bash-like shell *(separate repo, with alago-ga)*. | C, Bash | ✅ |
| **3** | **[philosophers](./Rank3/philo)** | Dining Philosophers concurrency problem. | C, Threads | ✅ |
| **4** | **[cub3D](https://github.com/Kopfdreher/cub3d)** | Wolfenstein-style 3D raycaster *(separate repo, with aabelkis)*. | C, MiniLibX | ✅ |
| **4** | **[CPP Modules 00–04](./Rank4/)** | OOP fundamentals: classes, polymorphism, inheritance. | C++ | ✅ |
| **4** | **[NetPractice](./Rank4/NetPractice)** | TCP/IP, subnetting, and routing exercises. | Network | ✅ |
| **5** | **[CPP Modules 05–09](./Rank5/)** | Exceptions, casts, templates, and STL containers. | C++ | ✅ |
| **5** | **[Inception](https://github.com/Kopfdreher/inception)** | Multi-container Docker stack *(separate repo)*. | Docker, NGINX | ✅ |
| **5** | **[webserv](https://github.com/Kopfdreher/webserv)** | HTTP/1.1 server in C++98 *(fork + [notes](./Rank5/webserv-notes/))*. | C++98, HTTP | ✅ |
| **6** | **[ft_transcendence](https://github.com/Kopfdreher/ft_transcendence)** | Full-stack multiplayer word-game platform **Dicteé** *(fork, team of 5)*. | TS, NestJS, React | ✅ |
| **6** | **[Exam prep](./Rank6/examprep)** | Final exam simulations (`mini_serv`, etc.). | C, Unix | ✅ |

---

## 🏆 Project Highlights

### 🎮 [ft_transcendence — Dicteé](https://github.com/Kopfdreher/ft_transcendence) · Rank 6 (Final Team Project)
Supervised multiplayer vocabulary platform for kids with parent-managed groups, vocab imports, and real-time **Word Building** & **Word Soup** lobbies synced over WebSockets.
* **Team:** Built with `tsternbe`, `kmooney`, `smanthey`, `avarghes` (see `MODULES.md` / `DEV.md` in repo).
* **Stack:** TypeScript, NestJS, React, WebSockets, Docker, ORM

### 🌐 [webserv](https://github.com/Kopfdreher/webserv) · Rank 5 (Team Project)
Custom C++98 HTTP/1.1 server from scratch with non-blocking sockets, I/O multiplexing (`poll`/`select`), request parsing, routing, and CGI. Study notes and tutorial in [Rank5/webserv-notes](./Rank5/webserv-notes/).
* **Stack:** C++98, Sockets, HTTP, CGI

### 🐳 [Inception](https://github.com/Kopfdreher/inception) · Rank 5
Docker Compose stack built from custom Debian images (no prebuilt images): TLS 1.2/1.3 NGINX (port 443 only), WordPress + php-fpm, and MariaDB with internal networking, named volumes, and secrets.
* **Stack:** Docker, Docker Compose, NGINX, WordPress, MariaDB

### 🧊 [cub3D](https://github.com/Kopfdreher/cub3d) · Rank 4 (Team Project)
Wolfenstein-style raycaster built with `aabelkis`: DDA ray-casting, directional wall textures, floor/ceiling colors, wall-sliding collision, and strict `.cub` map validation in MiniLibX.
* **Stack:** C, MiniLibX, Linear Algebra

### 🐚 [minishell](https://github.com/Kopfdreher/minishell) · Rank 3 (Team Project)
Functional bash-like shell built with [alago-ga](https://github.com/alago-ga): custom lexer/parser, AST, env expansion, quotes, heredoc, pipelines, redirections, built-ins, and signal handling (`Ctrl-C`, `Ctrl-D`, `Ctrl-\`).
* **Stack:** C, readline, `fork` / `execve` / `pipe` / `dup2`

### 🍝 [Philosophers](./Rank3/philo) · Rank 3
Dining Philosophers solution preventing starvation, data races, and deadlocks using `pthread` mutexes and precise time management.

### 📊 [push_swap](./Rank2/push_swap) & 🧪 [pipex](./Rank2/pipex) · Rank 2
* **push_swap:** Stack sorting with two stacks and a restricted instruction set (Turk / chunk-based algorithm).
* **pipex:** Unix pipeline recreation (`< infile cmd1 | cmd2 > outfile`) using `pipe()`, `dup2()`, and `fork()`.

---

## 🛠️ Skills & Technologies

* **Languages:** C, C++ (C++98/STL), TypeScript, Bash, SQL
* **Systems & DevOps:** Unix/Linux, File Descriptors, Memory Management, Threads & Processes, Sockets/HTTP, Docker & Compose, NGINX
* **Web:** NestJS, React, WebSockets, REST APIs, ORMs
* **Tools:** Git, Vim/Neovim, Valgrind, GDB, Makefiles

---

## 📬 Contact

[Website](https://www.sgavrilov.de) | [LinkedIn](https://www.linkedin.com/in/sergej-gavrilov)

---
*Sergej Gavrilov — 42 Berlin Common Core graduate.*
