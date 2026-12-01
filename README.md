# 📚 chanti-docs

> **La biblioteca gratuita de chanti.dev**: todas las guías, plantillas y PDFs que comparto en mis videos de **[@chanti.dev](https://www.instagram.com/chanti.dev)** sobre IA, agentes, Claude Code y desarrollo.

<p>
  <a href="https://github.com/devch-tech/chanti-docs/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/devch-tech/chanti-docs?style=flat-square&label=%E2%AD%90%20STARS&labelColor=black&color=e3b341"></a>
  <a href="LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/LICENCIA-MIT-44cc11?style=flat-square&labelColor=black"></a>
  <img alt="Idioma español" src="https://img.shields.io/badge/IDIOMA-ESPA%C3%91OL-e05d44?style=flat-square&labelColor=black">
  <img alt="28 guías" src="https://img.shields.io/badge/GU%C3%8DAS-28-0a84ff?style=flat-square&labelColor=black">
  <img alt="6 categorías" src="https://img.shields.io/badge/CATEGOR%C3%8DAS-6-fe7d37?style=flat-square&labelColor=black">
</p>

¿Llegaste desde un video donde dije *"comenta la palabra X y te lo envío"*? Ya no tienes que esperar: todo está aquí, abierto para todos.

> 💡 **Cómo descargar un PDF:** abre el archivo y pulsa el botón de descarga (↓) arriba a la derecha.
> ⭐ Si te sirve, dale una estrella al repo para encontrarlo fácil después.

---

## 🤖 IA y agentes

| Recurso | De qué va |
|---|---|
| [Roadmap: de ver código a construir agentes de IA](ia-y-agentes/roadmap-de-ver-codigo-a-construir-agentes-ia.pdf) | 4 repos de GitHub ordenados por prioridad de estudio: qué es cada uno, cómo instalarlo y cómo funciona por dentro |
| [Etapa 1 · Las bases](ia-y-agentes/etapa-1-las-bases.pdf) | Lista de repos para aprender desde cero, ordenados por etapas |
| [Estructura de un agente de IA (plantilla)](ia-y-agentes/estructura-agente-ia-plantilla.pdf) | Los 4 archivos (Agents.md, Context.md, Memory.md, Skills.md) para que tu agente no empiece de cero cada sesión |
| [Guía para correr IA en local](ia-y-agentes/guia-ia-en-local.pdf) | Ollama, LM Studio, CanIRun.ai, whichllm y llmfit: qué modelos soporta tu equipo y cómo ejecutarlos |
| [AI Gateway con LiteLLM y OmniRoute](ia-y-agentes/guia-ai-gateway-litellm-omniroute.pdf) | Un único endpoint para tus apps con varios proveedores de modelos detrás |
| [Hermes Desktop en Windows + OpenRouter](ia-y-agentes/hermes-desktop-setup-windows-openrouter.pdf) | Agente personal en tu PC: modelos gratis y locales, memoria, skills, MCP, bots y cron |
| [Moshi + VPS: tus agentes en el móvil](ia-y-agentes/moshi-vps-agentes-ia.pdf) | Prepara una VPS, conéctala a Moshi e instala Claude Code, Codex, OpenCode y Hermes |
| [Guía completa de Agent Reach](ia-y-agentes/guia-completa-agent-reach.pdf) | Instalación, configuración, actualización, solución de problemas y seguridad |
| [Guía de REA (Reverse Engineer Anything)](ia-y-agentes/guia-de-rea.pdf) | Herramienta open source para que un agente vea cómo funciona por dentro cualquier app |
| [Registra tu negocio en Business Hub de ChatGPT](ia-y-agentes/guia-business-hub-chatgpt.pdf) | Cómo reclamar y verificar el perfil de tu empresa en ChatGPT, paso a paso, con solución de problemas |

## ⚙️ Claude Code y orquestación de agentes

| Recurso | De qué va |
|---|---|
| [Mi settings.json de Claude Code](claude-code/settings-json-claude-code-guia.pdf) | Permisos, hooks de observabilidad, variables de entorno y Agent Teams |
| [Orquestación secuencial](claude-code/guia-orquestacion-secuencial-claude-code.pdf) | Cadena de 3 subagentes: investigador → analista → redactor |
| [Orquestación paralela](claude-code/orquestacion-paralela-guia.pdf) | Cómo implementarla y monitorizarla, con plantillas listas para copiar |
| [Orquestación en red](claude-code/guia-orquestacion-en-red.pdf) | 4 agentes (investigador, redactor, verificador y crítico) que comparten una pizarra: carpetas, todos los .md y cómo usarlo en Claude Code, Codex, Claude.ai y ChatGPT |
| [Spec Kit · Reto 25 días, día 1](claude-code/guia-spec-kit-dia-1.pdf) | Spec-Driven Development: del prompt suelto a tu primera especificación formal |
| [7 herramientas para exprimir Claude Code](claude-code/guia-7-herramientas-claude-code.pdf) | cmux, Linear, Playwright, CodeRabbit/Greptile, Mobbin, fal.ai/Higgsfield y VPS + Hermes: qué hace cada una, cómo instalarla y qué pedirle a Claude |
| [Arregla tu wifi lento con Claude Code](claude-code/guia-arregla-tu-wifi-claude-code.pdf) | El prompt completo para que Claude Code revise tu router, qué preparar antes, qué revisar antes de aceptar los cambios y cómo deshacerlos |
| [Enseña a un modelo abierto a trabajar como Claude](claude-code/guia-ensena-modelo-abierto-skill-distill.pdf) | Cómo funciona skill-distill, cómo instalar Claude Code, tmux, Ollama u omp y cómo convertir una sesión de Claude en una skill para DeepSeek, Qwen u otro modelo abierto |

## 💻 Desarrollo

| Recurso | De qué va |
|---|---|
| [Guía completa de microservicios](desarrollo/guia-microservicios.pdf) | De la teoría a la práctica con Java 21, Spring Boot, WebClient y Spring Cloud (77 páginas) |
| [IA + Sourcegraph: programa más rápido sin volverte peor programador](desarrollo/guia-ia-y-sourcegraph.pdf) | Mi protocolo para revisar el código que da la IA y cómo entender proyectos que no conoces |
| [3 tareas que puedes automatizar hoy](desarrollo/guia-3-tareas-automatizar-programador.pdf) | Code review, documentación y tests con IA, paso a paso |
| [Arquitectura serverless](desarrollo/guia-serverless.pdf) | Cómo funciona (API Gateway, Lambda, S3, colas y cron), cold start y límites, implementación paso a paso con AWS SAM y recursos para seguir aprendiendo |

## 🎬 Contenido y redes

| Recurso | De qué va |
|---|---|
| [Mi estrategia de contenido con Claude y 4 agentes](contenido/guia-estrategia-contenido-claude.pdf) | Datos reales de redes vía MCP de Windsor.ai + agentes de Tendencias, Creadores, Comunidad y Estratega |
| [Prompt para un dashboard de Instagram con Windsor.ai](contenido/prompt-dashboard-windsor-ai.pdf) | El prompt completo para analizar tu cuenta y montar el dashboard |
| [procedural-film](contenido/guia-procedural-film.pdf) | Skill que convierte un tema en un video vertical de 30 s hecho con JavaScript |

## 💼 Carrera

| Recurso | De qué va |
|---|---|
| [AI Job Search](carrera/guia-ai-job-search.pdf) | Instalación y uso paso a paso del repo ai-job-search para buscar trabajo con IA |

## 📖 Playbooks en español

| Recurso | De qué va |
|---|---|
| [El playbook del fundador](playbooks/el-playbook-del-fundador.pdf) | Cómo construir una startup nativa de IA |
| [El playbook del SDLC nativo de IA](playbooks/el-playbook-del-sdlc-nativo-de-ia.pdf) | Cómo transformar el ciclo de desarrollo de software con IA, etapa por etapa |

> Los playbooks son traducciones al español de artículos originales de Anthropic. Todos los derechos del contenido original son de sus autores.
