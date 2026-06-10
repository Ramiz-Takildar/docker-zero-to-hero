# 🐳 Docker Zero to Hero

> **Master Docker from basics to production-ready containerization**

[![Docker](https://img.shields.io/badge/Docker-24.0+-2496ED?logo=docker)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Compose-2.20+-2496ED?logo=docker)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive, hands-on course covering Docker fundamentals to advanced production patterns. Perfect for DevOps engineers, developers, and anyone looking to master containerization and build efficient, secure containerized applications.

---

## 📚 Course Overview

This course takes you from Docker basics to production-ready container management. Each chapter includes:
- 📖 **Comprehensive Theory** - Detailed explanations with architecture diagrams
- 🧪 **Hands-on Labs** - Real-world scenarios (3+ labs per chapter)
- 💼 **Interview Questions** - 15-20 questions with detailed answers per chapter
- ✅ **Best Practices** - Production-ready patterns and security considerations

**Total Duration:** 3-4 weeks with practice  
**Prerequisites:** Basic Linux command line knowledge

---

## 📋 Chapters

| # | Chapter | Topics | Labs | Time |
|---|---------|--------|------|------|
| 1 | [Docker Basics & Architecture](./chapter-01/) | Containers vs VMs, Docker architecture, installation | 3 | 2 days |
| 2 | [Images & Dockerfiles](./chapter-02/) | Image layers, Dockerfile instructions, base images | 3 | 3 days |
| 3 | [Containers & Lifecycle](./chapter-03/) | Run, exec, stop, logs, health checks | 3 | 2 days |
| 4 | [Networking](./chapter-04/) | Bridge, host, overlay, custom networks, DNS | 3 | 3 days |
| 5 | [Storage & Volumes](./chapter-05/) | Bind mounts, volumes, tmpfs, storage drivers | 3 | 2 days |
| 6 | [Docker Compose](./chapter-06/) | Multi-container apps, compose file, profiles | 3 | 3 days |
| 7 | [Multi-Stage Builds & Optimization](./chapter-07/) | Build stages, image size optimization, caching | 3 | 3 days |
| 8 | [Docker Security](./chapter-08/) | Non-root users, secrets scanning, cap drop | 3 | 3 days |
| 9 | [CI/CD Integration](./chapter-09/) | GitHub Actions, GitLab CI, registry management | 3 | 3 days |
| 10 | [Production Best Practices](./chapter-10/) | Orchestration basics, monitoring, troubleshooting | 3 | 4 days |

**Total:** 30+ hands-on labs, 150+ interview questions

---

## 🎯 Learning Paths

### 🟢 Beginner (0-1 year experience)
**Focus:** Chapters 1-4  
**Goal:** Master Docker basics and core concepts
- Understand container vs VM architecture
- Build and run Docker images
- Manage container lifecycle
- Configure basic networking

### 🟡 Intermediate (1-3 years experience)
**Focus:** Chapters 1-7  
**Goal:** Build production-ready containerized applications
- Optimize Docker images with multi-stage builds
- Manage persistent data with volumes
- Create multi-container applications with Compose
- Implement security best practices

### 🔴 Advanced/DevOps (3+ years experience)
**Focus:** All chapters  
**Goal:** Enterprise-grade container management
- Advanced security hardening
- CI/CD pipeline integration
- Production deployment patterns
- Monitoring and troubleshooting at scale

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Ramiz-Takildar/docker-zero-to-hero.git
cd docker-zero-to-hero
```

### 2. Set Up Prerequisites

```bash
# Install Docker Desktop (Mac/Windows)
# Download from https://www.docker.com/products/docker-desktop

# Or install Docker Engine (Linux)
# See https://docs.docker.com/engine/install/

# Verify installation
docker --version
docker-compose --version
```

### 3. Test Your Setup

```bash
# Run your first container
docker run hello-world

# Check Docker info
docker info
```

### 4. Start Learning

```bash
# Open the checklist
open CHECKLIST.md

# Start with Chapter 1
cd chapter-01
cat README.md
```

### 5. Track Your Progress

Use [CHECKLIST.md](./CHECKLIST.md) to track your learning progress:

```bash
# Edit checklist
vim CHECKLIST.md

# Mark items complete: [ ] → [x]
# Commit your progress
git add CHECKLIST.md
git commit -m "Progress: Completed Chapter 1"
```

---

## 📖 How to Use This Course

### For Each Chapter:

1. **📚 Read Theory** - Start with `README.md` in each chapter
2. **🧪 Complete Labs** - Follow step-by-step instructions in `LABS.md`
3. **💼 Review Questions** - Study interview questions in `INTERVIEW.md`
4. **✅ Mark Progress** - Update `CHECKLIST.md` as you complete sections
5. **🔄 Practice** - Repeat labs, experiment with variations

### Study Tips:

- **Don't rush** - Understanding > Speed
- **Type everything** - Don't copy-paste, type to learn
- **Experiment** - Try variations of examples
- **Break things** - Learn by fixing errors
- **Document** - Keep notes of learnings
- **Review** - Revisit previous chapters

---

## 🎓 Certification Alignment

This course prepares you for:

| Certification | Chapters | Focus Areas |
|---------------|----------|-------------|
| **Docker Certified Associate** | 1-10 | All topics, security, networking, storage |
| **CKAD** (Application Developer) | 1-7 | Container basics, multi-container apps |
| **DevOps certifications** | 1-10 | CI/CD, production patterns |

---

## 💡 Key Features

### ✅ Comprehensive Coverage
- From basics to advanced production patterns
- Real-world scenarios throughout
- Security best practices in every chapter

### ✅ Hands-On Learning
- 30+ practical labs
- Step-by-step instructions
- Verification steps for each lab

### ✅ Interview Ready
- 150+ interview questions
- Detailed answers with examples
- Scenario-based questions

### ✅ Production Focus
- Security hardening
- Image optimization
- CI/CD integration
- Multi-stage build patterns
- Monitoring and logging

---

## 🔧 Prerequisites

### Required:
- ✅ Docker Desktop or Docker Engine installed
- ✅ Basic command line knowledge
- ✅ Text editor (VS Code recommended)
- ✅ Git installed

### Recommended:
- 📚 Basic Linux commands
- 📚 Understanding of networking basics
- 📚 Familiarity with Git

### Tools to Install:
```bash
# Docker Desktop includes:
# - Docker Engine
# - Docker Compose
# - Docker CLI

# Additional helpful tools
brew install dive        # Analyze Docker image layers
brew install hadolint    # Dockerfile linter
brew install trivy       # Container security scanner
```

---

## 💰 Cost Management

**All labs are completely free:**

- ✅ No cloud provider charges
- ✅ Everything runs locally
- ✅ Pulling images is free (within Docker Hub limits)

### Docker Hub Limits (Free Tier):
- 200 image pulls per 6 hours for anonymous users
- Unlimited pulls for public images you own

---

## 📊 Progress Tracking

### Option 1: CHECKLIST.md (Recommended)
Track progress in Git:
```bash
vim CHECKLIST.md
# Mark items: [ ] → [x]
git commit -am "Progress update"
```

### Option 2: GitHub Issues
Create issues for each chapter and close as you complete them.

### Option 3: Personal Notes
Keep a learning journal with:
- What you learned
- Challenges faced
- Questions to research
- Key takeaways

---

## 🤝 Contributing

Found an error? Have a suggestion? Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📚 Additional Resources

### Official Documentation:
- [Docker Documentation](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Compose](https://docs.docker.com/compose/)

### Community:
- [Docker Forums](https://forums.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [r/docker](https://www.reddit.com/r/docker/)

### Tools:
- [Dive](https://github.com/wagoodman/dive) - Explore Docker layers
- [Hadolint](https://github.com/hadolint/hadolint) - Dockerfile linter
- [Trivy](https://github.com/aquasecurity/trivy) - Security scanner

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Ramiz Takildar**

- GitHub: [@Ramiz-Takildar](https://github.com/Ramiz-Takildar)

---

## ⭐ Show Your Support

If you find this course helpful, please:
- ⭐ Star this repository
- 🔄 Share with others
- 📝 Provide feedback
- 🐛 Report issues

---

## 🗺️ Roadmap

- [ ] Chapters 1-10 complete
- [ ] 30+ hands-on labs
- [ ] 150+ interview questions
- [ ] Video tutorials (coming soon)
- [ ] Practice exams
- [ ] Real-world projects

---

**Ready to master Docker? Start with [Chapter 1](./chapter-01/)!** 🚀

---

<div align="center">

**[⬆ Back to Top](#-docker-zero-to-hero)**

Made with ❤️ for the DevOps community

</div>
