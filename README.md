# Hi, I'm Patryk 👋

Software developer and student at **[Codam](https://www.codam.nl/)**, the Amsterdam campus of the **42 network** coding school, where I learned to program the hard way: peer-to-peer, project by project, in C, assembly and Unix, with no lectures and no copy-paste.

I like getting close to the machine: syscalls, memory, threads, sockets, containers. Before 42 I built front-end apps in **React**.

```c
while (alive)
    learn(build(something_new));
```

### 🌡️ Now building: [stm32-weather-station](https://github.com/PatrykSkrucha/stm32-weather-station)

A **bare-metal weather station** in C on an STM32F401RE (ARM Cortex-M4), with no HAL and no CMSIS, only registers and the reference manual. It reads the temperature from a BME280 sensor and shows it live on an OLED display.

- **Boot from scratch:** my own linker script, vector table and startup code
- **I2C driver at register level:** polling with timeouts and bus error handling, shared by the sensor and the display
- **BME280 sensor:** calibration readout and fixed-point temperature compensation
- **SSD1306 OLED:** text drawn into a framebuffer and sent over I2C
- **84 MHz from the PLL:** clock tree, flash wait states and bus dividers set by hand
- **SysTick time base:** 1 ms tick and a non-blocking main loop
- **Interrupts and debugging:** button on EXTI, HardFaults traced in GDB from the stacked PC

**Next:** Wi-Fi/MQTT through an ESP32 connected over UART.

### 🛠️ Tech I work with

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![Assembly](https://img.shields.io/badge/x86--64_Assembly-555555?style=flat&logo=intel&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### 🚀 Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**webserv_asm**](https://github.com/PatrykSkrucha/webserv_asm) | A forking HTTP server (GET + POST) written in pure x86-64 assembly, no libc | Assembly, Linux syscalls |
| [**libasm**](https://github.com/PatrykSkrucha/libasm) | libc functions and a linked-list toolkit rewritten in NASM | NASM, C |
| [**inception**](https://github.com/PatrykSkrucha/inception) | Self-built Docker infrastructure: NGINX (TLS 1.3), WordPress, MariaDB, Redis, Adminer, FTP | Docker Compose, Debian |
| [**philosophers**](https://github.com/PatrykSkrucha/philosophers) | The dining philosophers problem with POSIX threads and mutexes, no data races | C, pthreads |
| [**push_swap**](https://github.com/PatrykSkrucha/push_swap) | Sorts integers on two stacks with a minimal set of moves, plus a checker | C, algorithms |
| [**minitalk**](https://github.com/PatrykSkrucha/minitalk) | Client/server that sends text bit by bit over UNIX signals | C, signals |

<details>
<summary><b>More from the 42 curriculum</b></summary>

- [**FdF**](https://github.com/PatrykSkrucha/fdf) – 3D wireframe renderer: isometric projection and Bresenham lines from a height map ([MLX42](https://github.com/codam-coding-college/MLX42))
- [**cub3d**](https://github.com/PatrykSkrucha/cub3d) – scene/map parser and validator for a raycasting engine ([MLX42](https://github.com/codam-coding-college/MLX42))
- [**netpractice**](https://github.com/PatrykSkrucha/netpractice) – TCP/IP addressing and subnetting exercises
- [**get_next_line**](https://github.com/PatrykSkrucha/get_next_line) – read a file line by line, any buffer size, many fds
- [**ft_printf**](https://github.com/PatrykSkrucha/ft_printf) – my own `printf` built on variadic arguments
- [**libft**](https://github.com/PatrykSkrucha/libft) – my own C standard library, used across later projects
- [**piscine**](https://github.com/PatrykSkrucha/piscine) – the 4-week C & shell bootcamp where it all started

</details>

<details>
<summary><b>Earlier React projects</b></summary>

- [**todoapp**](https://github.com/PatrykSkrucha/todoapp) – drag-and-drop to-do list with hooks, Material-UI and localStorage ([live demo](https://patrykskrucha.github.io/todoapp/))
- [**burgerApp**](https://github.com/PatrykSkrucha/burgerApp) – burger builder with live pricing and orders saved to Firebase

</details>

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patryk-skrucha-b2ab60174/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:patryk.skrucha@gmail.com)
