# Graph-Eon - The Age of Visual Algorithms

<div align="center">

![Graph-Eon Logo](./docs/images/logo.png)

**An interactive, real-time data structures and algorithms visualizer**

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)](https://svelte.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

[🚀 Live Demo](https://Graph-Eon.kalvium.com) • [📖 Documentation](https://github.com/kalvium/Graph-Eon/wiki) • [🐛 Report Bug](https://github.com/kalvium/Graph-Eon/issues) • [✨ Request Feature](https://github.com/kalvium/Graph-Eon/issues)

**Builting with ❤️ by [Graph-Eon](https://vigneshwaranp.pages.dev)**

</div>

---

## 📖 Table of Contents

- [About Graph-Eon](#-about-Graph-Eon)
- [Features](#-features)
- [Demo](#-demo)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Architecture](#-architecture)
- [Usage](#-usage)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Team](#-team)

---

## 🎯 About Graph-Eon

**Graph-Eon** (pronounced "Graph-eeon") is an innovative platform that helps students and educators **visually understand** data structures and algorithms. Write code in multiple languages and watch it come to life with real-time, step-by-step visualizations.

### Why Graph-Eon?

- 📚 **Learn by Seeing** - Visual learning is proven to be more effective
- 🎓 **Educational Focus** - Designed specifically for teaching and learning DSA
- 💻 **Multi-Language** - Support for Python, JavaScript, Java, and C++
- ⚡ **Real-Time** - See your code execute step-by-step
- 🔒 **Secure** - Sandboxed execution environment
- 🌐 **Free & Open Source** - Always free for students and educators

### What Makes Graph-Eon Different?

Unlike traditional coding platforms, Graph-Eon doesn't just run your code—it **visualizes** it. Every swap in a sorting algorithm, every node traversal in a tree, every operation in a data structure is animated in real-time, making abstract concepts concrete.

---

## ✨ Features

### 🎨 Real-Time Visualization
- **Step-by-Step Animation** - Watch algorithms execute one step at a time
- **Interactive Controls** - Play, pause, step forward/backward through execution
- **Multiple Views** - Array visualizations, tree diagrams, graph representations
- **Customizable Speed** - Control animation speed to match your learning pace

### 💻 Professional Code Editor
- **Monaco Editor** - The same editor powering VS Code
- **Syntax Highlighting** - Support for 4+ programming languages
- **Auto-Completion** - Intelligent code suggestions
- **Error Detection** - Real-time syntax checking
- **Themes** - Light and dark mode support

### 🔐 Secure Execution
- **Sandboxed Environment** - Code runs in isolated containers
- **Resource Limits** - Memory and CPU constraints
- **Timeout Protection** - Prevents infinite loops
- **Safe by Default** - No access to system resources

### 🎓 Educational Tools
- **Algorithm Templates** - Pre-built examples for common algorithms
- **Step Annotations** - Explanations for each visualization step
- **Complexity Analysis** - See time and space complexity
- **Comparison Mode** - Compare different algorithm approaches

### 👥 Collaboration Features
- **Share Code** - Generate unique URLs for your visualizations
- **Fork Snippets** - Build upon others' work
- **Public Gallery** - Browse community algorithms
- **Like & Comment** - Engage with the community

### 📊 Analytics
- **Execution History** - Track all your runs
- **Performance Metrics** - Execution time and memory usage
- **Progress Tracking** - See your learning journey


---

## 🛠️ Tech Stack

### Frontend
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript
- **[Svelte](https://svelte.dev/)** - Reactive UI framework
- **[Monaco Editor](https://microsoft.github.io/monaco-editor/)** - Code editor
- **[D3.js](https://d3js.org/)** - Data visualization
- **[Tailwind CSS](https://tailwindcss.com/)** - Styling
- **[Vite](https://vitejs.dev/)** - Build tool

### Backend
- **[Node.js](https://nodejs.org/)** - JavaScript runtime
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe backend
- **[Express](https://expressjs.com/)** - Web framework
- **[PostgreSQL](https://www.postgresql.org/)** - Primary database
- **[Redis](https://redis.io/)** - Caching & sessions
- **[Socket.io](https://socket.io/)** - Real-time communication

### Execution Engine
- **[Python](https://www.python.org/)** + **[FastAPI](https://fastapi.tiangolo.com/)** - Algorithm execution
- **[Docker](https://www.docker.com/)** - Container isolation
- **[RestrictedPython](https://github.com/zopefoundation/RestrictedPython)** - Sandboxing

### Infrastructure
- **[Docker Compose](https://docs.docker.com/compose/)** - Service orchestration
- **[Nginx](https://www.nginx.com/)** - Reverse proxy
- **[GitHub Actions](https://github.com/features/actions)** - CI/CD

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v20+) - [Download](https://nodejs.org/)
- **Python** (v3.10+) - [Download](https://www.python.org/)
- **Docker** & **Docker Compose** - [Download](https://www.docker.com/)
- **PostgreSQL** (v15+) - [Download](https://www.postgresql.org/)
- **Redis** (v7+) - [Download](https://redis.io/)
- **Git** - [Download](https://git-scm.com/)

### Quick Start

#### 1. Clone the Repository

```bash
git clone https://github.com/Graph-Eon.git
cd Graph-Eon
```

#### 2. Install Dependencies

```bash
# Install all dependencies
npm install

# Or install individually
cd packages/frontend && npm install
cd ../backend && npm install
cd ../python-service && pip install -r requirements.txt
```

#### 3. Environment Setup

```bash
# Copy environment files
cp packages/backend/.env.example packages/backend/.env
cp packages/frontend/.env.example packages/frontend/.env
cp packages/python-service/.env.example packages/python-service/.env

# Edit .env files with your configuration
```

**Backend `.env` (minimum required):**
```env
DATABASE_URL=postgresql://user:password@localhost:5432/Graph-Eon
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-super-secret-key-change-me
PYTHON_SERVICE_URL=http://localhost:8000
PORT=3000
```

#### 4. Database Setup

```bash
# Create database
createdb Graph-Eon

# Run migrations
cd packages/backend
npm run migrate
```

#### 5. Start Development Servers

**Option A: Using Docker Compose (Recommended)**

```bash
# Start all services with one command
docker-compose up -d

# View logs
docker-compose logs -f

# Services will be available at:
# Frontend:  http://localhost:5173
# Backend:   http://localhost:3000
# Python:    http://localhost:8000
```

**Option B: Manual Start**

```bash
# Terminal 1: Frontend
cd packages/frontend
npm run dev

# Terminal 2: Backend
cd packages/backend
npm run dev

# Terminal 3: Python Service
cd packages/python-service
uvicorn app.main:app --reload
```

#### 6. Open Your Browser

Navigate to **http://localhost:5173** and start visualizing!

### Verify Installation

```bash
# Check all services are running
curl http://localhost:5173      # Frontend
curl http://localhost:3000/health  # Backend
curl http://localhost:8000/health  # Python service
```

**🎉 You're all set!** Check out the [full documentation](https://github.com/Graph-Eon/wiki) for more details.

---

## 🏗️ Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────┐
│                    User's Browser                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │  Frontend (TypeScript + Svelte)                 │   │
│  │  - Monaco Editor                                │   │
│  │  - Canvas Visualization                         │   │
│  │  - Real-time Controls                           │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                         ↕ HTTP/WebSocket
┌─────────────────────────────────────────────────────────┐
│               Backend (TypeScript + Express)             │
│  - Authentication & Authorization                        │
│  - Code Storage & Management                             │
│  - Rate Limiting & Security                              │
│  - WebSocket for Real-time                               │
└─────────────────────────────────────────────────────────┘
                         ↕
        ┌────────────────┴────────────────┐
        ↓                                  ↓
┌──────────────────┐            ┌──────────────────┐
│  Python Service  │            │  Docker Runners  │
│  (FastAPI)       │            │                  │
│  - Algorithm     │            │  - Java          │
│    Execution     │            │  - C++           │
│  - Sandboxing    │            │  - Go            │
│  - Visualization │            │  - JavaScript    │
│    Data Gen      │            │                  │
└──────────────────┘            └──────────────────┘
```

### Why Hybrid TypeScript + Python?

**TypeScript (Frontend + Backend API):**
- ✅ Type safety prevents bugs
- ✅ Share types between frontend and backend
- ✅ Fast development with great tooling
- ✅ Excellent for APIs and UIs

**Python (Algorithm Execution):**
- ✅ Perfect syntax for teaching algorithms
- ✅ Easy sandboxing and security
- ✅ NumPy for advanced data structures
- ✅ Clean, readable code

**Docker (Multi-Language Support):**
- ✅ Secure isolation for each language
- ✅ Resource limits (CPU, memory)
- ✅ Easy to add new languages

### Data Flow

```
User writes code → Frontend sends to Backend → Backend routes to executor
                                                         ↓
                      ← Backend returns results ← Python/Docker executes
                                                         ↓
Frontend visualizes ← Receives visualization steps
```

**[See detailed architecture →](https://github.com/Graph-Eon/wiki/)**

---

## 💡 Usage

### Basic Example: Bubble Sort

1. **Select Algorithm**: Choose "Bubble Sort" from the algorithm selector
2. **Write/Modify Code**: Edit the pre-filled template
   ```python
   def bubble_sort(arr):
       n = len(arr)
       for i in range(n):
           for j in range(0, n-i-1):
               if arr[j] > arr[j+1]:
                   arr[j], arr[j+1] = arr[j+1], arr[j]
       return arr
   
   bubble_sort([64, 34, 25, 12, 22, 11, 90])
   ```
3. **Run**: Click the "Run" button
4. **Visualize**: Watch the animation
5. **Control**: Use play/pause/step controls to navigate

### Advanced: Custom Data Structure

```python
class Stack:
    def __init__(self):
        self.items = []
    
    def push(self, item):
        self.items.append(item)
        visualize_stack(self.items)  # Custom visualization
    
    def pop(self):
        if not self.is_empty():
            item = self.items.pop()
            visualize_stack(self.items)
            return item
        return None
    
    def is_empty(self):
        return len(self.items) == 0

# Use it
stack = Stack()
stack.push(10)
stack.push(20)
stack.push(30)
stack.pop()
```

### Sharing Your Visualization

1. Click the "Share" button
2. Get a unique URL: `https://Graph-Eon.com` or `https://Graph-Eon.org`
3. Share with students, teachers, or the community!

**[More examples →](https://github.com/Graph-Eon/wiki/)**

---

## 🗺️ Roadmap

### ✅ Phase 1: MVP (Completed)
- [x] Basic visualization for sorting algorithms
- [x] Python code execution
- [x] Monaco Editor integration
- [x] Simple UI with controls

### 🚧 Phase 2: Core Features (In Progress)
- [x] TypeScript + Svelte frontend
- [x] Express backend with PostgreSQL
- [x] Python FastAPI execution service
- [x] Docker multi-language support
- [ ] User authentication
- [ ] Code snippet storage
- [ ] Public gallery

### 🔮 Phase 3: Enhanced Features (Planned)
- [ ] Tree visualization (BST, AVL, Red-Black)
- [ ] Graph algorithms (BFS, DFS, Dijkstra)
- [ ] Advanced data structures (Heap, Trie, Graph)
- [ ] Real-time collaboration
- [ ] Code comparison mode
- [ ] Mobile app (React Native)

### 🌟 Phase 4: Advanced Features (Future)
- [ ] AI-powered code suggestions
- [ ] Custom visualization builder
- [ ] Classroom mode for teachers
- [ ] Assignment system
- [ ] Progress tracking & gamification
- [ ] Integration with LMS platforms

**[View detailed roadmap →](https://github.com/kalvium/Graph-Eon/projects/1)**

---

## 🤝 Contributing

We love contributions! Graph-Eon is an open-source project, and we welcome contributions from developers of all skill levels.

### Ways to Contribute

- 🐛 **Report Bugs** - Found an issue? [Report it](https://github.com/Graph-Eon/issues)
- ✨ **Suggest Features** - Have an idea? [Share it](https://github.com/Graph-Eon/issues)
- 📝 **Improve Documentation** - Help others understand Graph-Eon better
- 💻 **Write Code** - Fix bugs or add features
- 🎨 **Design** - Improve UI/UX
- 🧪 **Test** - Help us test new features

### Quick Start for Contributors

1. **Fork the repository**
2. **Create a branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**
4. **Test your changes**: `npm run test`
5. **Commit**: `git commit -m 'Add amazing feature'`
6. **Push**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### Development Guidelines

- ✅ Write TypeScript (not JavaScript)
- ✅ Follow existing code style
- ✅ Add tests for new features
- ✅ Update documentation
- ✅ Keep commits atomic and well-described
- ✅ Reference issues in commits (`Fixes #123`)

### Code of Conduct

Please read our [Code of Conduct](./CODE_OF_CONDUCT.md). We're committed to making Graph-Eon a welcoming and inclusive project.

**[Full Contributing Guide →](./CONTRIBUTING.md)**

---

## 📄 License

Graph-Eon is open-source software licensed under the **MIT License**.

```
MIT License

Copyright (c) 2024 Graph-Eon

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**[View full license →](./LICENSE)**

---

## 👥 Team

### Core Team

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/yourusername">
        <img src="https://github.com/yourusername.png" width="100px;" alt=""/>
        <br />
        <sub><b>Your Name</b></sub>
      </a>
      <br />
      <sub>Project Lead</sub>
    </td>
    <td align="center">
      <a href="https://github.com/teammate1">
        <img src="https://github.com/teammate1.png" width="100px;" alt=""/>
        <br />
        <sub><b>Teammate 1</b></sub>
      </a>
      <br />
      <sub>Frontend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/teammate2">
        <img src="https://github.com/teammate2.png" width="100px;" alt=""/>
        <br />
        <sub><b>Teammate 2</b></sub>
      </a>
      <br />
      <sub>Backend Developer</sub>
    </td>
  </tr>
</table>

### Contributors

Thanks to all our amazing contributors! 🎉

[![Contributors](https://contrib.rocks/image?repo=graph-eon/Graph-Eon)](https://github.com/Graph-Eon/graphs/contributors)

**Want to see your name here? [Contribute!](#-contributing)**

---

## 🙏 Acknowledgments

- **[Monaco Editor](https://microsoft.github.io/monaco-editor/)** - For the amazing code editor
- **[Judge0](https://judge0.com/)** - Inspiration for code execution
- **[VisualAlgo](https://visualgo.net/)** - Inspiration for visualizations
- **[Kalvium](https://kalvium.com)** - For supporting this project
- **All our contributors** - For making Graph-Eon better every day!

---

## 📞 Contact & Support

- 🌐 **Website**: [graph-eon.com](https://graph-eon.com)
- 📧 **Email**: Graph-Eon@graph-eon.com
- 💬 **Discord**: [Join our community](https://discord.gg/graph-eon)
- 🐦 **Twitter**: [@graph-eonlearning](https://twitter.com/graph-eonlearning)
- 📝 **Blog**: [blog.graph-eon.com](https://blog.grapheon.com)

### Getting Help

- 📖 **Documentation**: [Wiki](https://github.com/Graph-Eon/wiki)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/Graph-Eon/discussions)
- 🐛 **Issues**: [Bug Reports](https://github.com/Graph-Eon/issues)
- ❓ **FAQ**: [Frequently Asked Questions](https://github.com/Graph-Eon/wiki/FAQ)

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=graphs/Graph-Eon&type=Date)](https://star-history.com/#graph-eon/Graph-Eon&Date)

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/Graph-Eon?style=social)
![GitHub forks](https://img.shields.io/github/forks/Graph-Eon?style=social)
![GitHub issues](https://img.shields.io/github/issues/Graph-Eon)
![GitHub pull requests](https://img.shields.io/github/issues-pr/Graph-Eon)
![GitHub](https://img.shields.io/github/license/Graph-Eon)
![GitHub contributors](https://img.shields.io/github/contributors/Graph-Eon)

---

<div align="center">

**Made with ❤️ by [Graph-Eon](https://graph-eon.com)**

**Empowering students to learn through visualization**

[⬆ Back to top](#Graph-Eon---The-Age-of-visual-Algorithms)

</div>