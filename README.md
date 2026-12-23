<img src="banner.png" alt="AI that knows when to ask you. Decision models and recommendation systems. siradj-lamri.vercel.app" width="100%">

# Siradj Mounir Lamri

**I build AI that makes a decision, says how sure it is, and asks a person when it isn't.**

Decision models, recommendation systems, AI security and governance. Based in Oran, Algeria. I work in English, French and Arabic.

[Portfolio](https://siradj-lamri.vercel.app) · [LinkedIn](https://www.linkedin.com/in/siradj-lamri) · [Email](mailto:siradjmounirlamri@gmail.com) · [En français](#en-français)

## Contents

1. [The problem I work on](#the-problem-i-work-on)
2. [How it works](#how-it-works)
3. [What I can do for your team](#what-i-can-do-for-your-team)
4. [Open source](#open-source)
5. [Client work](#client-work)
6. [Projects](#projects)
7. [Free courses](#free-courses)
8. [Writing](#writing)
9. [Community](#community)
10. [Tools I use](#tools-i-use)
11. [En français](#en-français)
12. [Work with me](#work-with-me)

## The problem I work on

Most AI gives you an answer. It doesn't tell you when to doubt it.

That is fine for a draft email. It is a problem when the AI approves a request, sends a customer to the wrong team, or recommends the wrong product, and nobody notices.

Many companies also use one large, expensive model for everything, even for small decisions that repeat all day. A small model can handle those faster and for less, and your data can stay on your own servers.

## How it works

```mermaid
flowchart LR
    A[Request] --> B{Do your rules<br>need a person?}
    B -- Yes --> P[A person decides]
    B -- No --> C[Small model decides<br>and says how sure it is]
    C --> D{Sure enough?}
    D -- Yes --> E[Done automatically]
    D -- No --> P
    P --> F[The answer helps<br>improve the model]
```

1. **Your rules come first.** Some requests always go to a person.
2. **The model decides, with a score.** The score is tested on cases the model has never seen.
3. **You choose the limit.** Raise it for more safety. Lower it for more automation.

You can [move the limit yourself](https://siradj-lamri.vercel.app) on my portfolio.

## What I can do for your team

| You need | What I build |
| --- | --- |
| The same decision made again and again | A decision model that approves, routes or prioritizes, and sends unclear cases to a person |
| Better suggestions for customers or learners | A recommendation system that gives the reason for each choice |
| Lower AI costs | Small models for routine work. The large model runs only when it is needed |
| Control over your data and your AI | Limits on what a model can see and decide, and a written record of its tests |
| A team that can use AI and question it | Hands-on training in English, French or Arabic |

## Open source

### Laya

[Laya](https://github.com/NandhaKishorM/laya) is an open-source engine for AI decisions. It answers set questions, such as "which team should handle this message?", without writing text.

| Contribution | What it does | Status |
| --- | --- | --- |
| [Batch decisions, #387](https://github.com/NandhaKishorM/laya/pull/387) | Takes up to 256 messages in one request and returns a decision for each. Refuses requests that are too large with a clear error | Merged |
| [GPU warning, #9](https://github.com/NandhaKishorM/laya/pull/9) | Tells you what to do when the engine silently moves from the graphics card to the slower processor | Merged |

### Laya-Ignite

[Laya-Ignite](https://github.com/sirgio03/laya-ignite) helps you start when you have no training data. You describe a decision in plain words, and it writes the training examples, including tricky ones like "do **not** cancel my account".

It is an early prototype. [Try the demo](https://huggingface.co/spaces/Lamri26/laya-ignite) or [read the discussion](https://github.com/NandhaKishorM/laya/discussions/495).

## Client work

**Philigram, a mobile game studio in France.** Since November 2026.

I build automation and internal tools for the team. The details stay private to the studio.

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| **Bousla** | A learning platform that adapts to each student. Built with Abdelaziz Mansouri | 1st place, SYNC Hackathon, October 2026 |
| **[Wasl](https://github.com/metworkdz/wasl)** | Group purchases, shared rides and surplus meals for students. Built in 24 hours with Nedder Mohammed El Amine and Aymen Bennaoum, for Metwork | 3rd place, Bootcamp 1.0 Campus Reboot, December 2026 |
| **[CourseWorth](https://github.com/sirgio03/COURSE-OR-KHORTI)** | Helps you decide if an online course is worth your time | Open code |
| **Tifli** | Software for nurseries: check-ins, daily notes, payments and messages to parents | Commercial |

## Free courses

- [When to trust an AI](https://siradj-lamri.vercel.app/courses/decision-models): five short lessons, no code
- [Visual hierarchy](https://siradj-lamri.vercel.app/courses/visual-hierarchy): ten lessons, each with something to try
- [All courses](https://siradj-lamri.vercel.app/courses)

## Writing

- [What really slows down AI in Algeria](https://siradj-lamri.vercel.app/writing/ai-adoption-algeria)
- [Show people how sure the AI is](https://siradj-lamri.vercel.app/writing/show-how-sure-the-ai-is)
- [24 hours, 3 people, 1 goal: building Wasl](https://siradj-lamri.vercel.app/writing/wasl-24-hours)

## Community

- I am co-president of GDG On Campus USTO-MB, a community of more than 100 members in Oran
- I am a freelance mentor at Next Learn Center
- I run sessions with Metwork, and gave a design workshop with AIESEC in Oran
- I keep a page about [the people who taught me](https://siradj-lamri.vercel.app/people)

## Tools I use

| Area | Tools |
| --- | --- |
| Decision models | PyTorch, scikit-learn, LightGBM, ONNX Runtime |
| Language models | Laya, Qwen with QLoRA, Hugging Face Transformers, Algerian dialect |
| Building and running | Python, FastAPI, SQL, TypeScript, Next.js, Docker, Linux |

## En français

**Je crée des IA qui prennent une décision, indiquent leur niveau de certitude, et demandent à une personne quand elles ne sont pas sûres.**

Ce que je peux faire pour votre entreprise :

- **Modèles de décision** : valider, orienter ou classer vos demandes par priorité
- **Systèmes de recommandation** : proposer le bon produit, avec la raison de chaque choix
- **Réduction des coûts** : de petits modèles pour les tâches courantes
- **Sécurité et gouvernance** : ce que l'IA peut voir, ce qu'elle peut décider, et qui en est responsable
- **Formation** : des sessions pratiques en français, en arabe ou en anglais

Vos données peuvent rester sur vos serveurs. Je suis à Oran, et je travaille aussi à distance.

## Work with me

Does your team make the same decision again and again? Tell me which one, how often, and what happens when it goes wrong.

[siradjmounirlamri@gmail.com](mailto:siradjmounirlamri@gmail.com) · [siradj-lamri.vercel.app](https://siradj-lamri.vercel.app)
