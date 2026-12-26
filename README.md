# Building AI Agents : de la démo à la production, dans nos langues et en sécurité

Matériel des ateliers TDEV Festival 2026 : **Cotonou** (Extended, 26 décembre) et **Lomé** (22 novembre).

## Participants de Cotonou, commencez ici

| | |
|---|---|
| **L'arène : faites craquer l'agent** | **[Ouvrir l'arène](https://cherif-tg.github.io/Tdev_fest_workshop/arene.html)** (téléphone ou ordinateur, sans compte ni installation) |
| **Le notebook de l'atelier** | [![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cherif-tg/Tdev_fest_workshop/blob/main/agents_production_extended_cotonou.ipynb) |

L'arène est une **simulation** : aucun vrai compte, aucun vrai modèle, rien n'est envoyé. MobiPay est un service fictif.

## Ce que contient le notebook de Cotonou

| Partie | Contenu | Besoin |
|---|---|---|
| 1. Production | Outils avec règles en code, budget d'étapes, clé unique, journal | rien |
| 2. Nos langues | Traduction en fon, éwé, yoruba, kabiyè ou haoussa, avec montants et termes métier protégés | internet, GPU conseillé, environ 2,5 Go |
| 3. Sécurité | Six attaques contre quatre niveaux de protection, puis la vôtre | rien |
| 4. Évaluer | Jeu de questions, seuils et décision d'ouverture | rien |

Les parties 1, 3 et 4 tournent sans GPU, sans clé et sans téléchargement.

## Atelier de Lomé

| Notebook | Contenu |
|---|---|
| [`workshop_langues_locales_tdev.ipynb`](https://colab.research.google.com/github/cherif-tg/Tdev_fest_workshop/blob/main/workshop_langues_locales_tdev.ipynb) | Traduction français-éwé avec NLLB-200, audit d'un LLM en français et en éwé, FAQ multilingue |
| [`workshop_agents_langgraph_tdev.ipynb`](https://colab.research.google.com/github/cherif-tg/Tdev_fest_workshop/blob/main/workshop_agents_langgraph_tdev.ipynb) | RAG documentaire, agent LangGraph, garde-fous et évaluation |

L'audit de LLM et l'agent LangGraph demandent un jeton Hugging Face en lecture. Sur Colab, rangez-le dans les *Secrets* sous le nom `HF_TOKEN`, jamais dans une cellule.

## Exécution locale

Python 3.10 ou plus récent.

```bash
git clone https://github.com/cherif-tg/Tdev_fest_workshop.git
cd Tdev_fest_workshop
python -m venv .venv && source .venv/bin/activate   # sous Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook agents_production_extended_cotonou.ipynb
```

L'arène s'ouvre aussi sans internet : double-cliquez sur `arene.html`.

## Limites à connaître

- Les traductions sont **automatiques**. Un locuteur doit les valider avant tout usage réel.
- Dans nos essais, « Le code PIN est personnel, ne le communiquez à personne » est revenu de l'éwé en « Ce témoignage est à toi, garde-le en secret ». L'erreur peut venir de l'aller ou du retour.
- Le score chrF aller-retour est un signal d'alerte, pas une note de qualité.
- L'agent de l'arène suit des règles volontairement crédules. Un vrai modèle résiste à certaines de ces attaques et cède à d'autres.

## Modèles et licences

| Modèle | Langues utiles ici | Licence |
|---|---|---|
| [NLLB-200 distillé 600M](https://huggingface.co/facebook/nllb-200-distilled-600M) | fon, éwé, yoruba, kabiyè, haoussa | CC-BY-NC 4.0 ; sa fiche précise qu'il n'est pas publié pour un déploiement en production |
| [MADLAD-400 3B](https://huggingface.co/google/madlad400-3b-mt) | plus de 400 langues, dont le fon | Apache 2.0 |
| [MMS-TTS fon](https://huggingface.co/facebook/mms-tts-fon) | synthèse vocale en fon | CC-BY-NC 4.0 |

## Pour aller plus loin

- [Masakhane](https://www.masakhane.io), recherche en NLP pour les langues africaines
- [Common Voice](https://commonvoice.mozilla.org), pour enregistrer des voix dans votre langue
- [OWASP Top 10 des applications agentiques](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/)
- [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/), Meta AI

## Auteur

**TENGA Cherif Abdel Azize**, Data Scientist et AI Engineer, Lead Data et IA de la communauté TDEV
[GitHub](https://github.com/cherif-tg) · [Hugging Face](https://huggingface.co/cheriftenga)

Contributions bienvenues : questions de test dans votre langue, corrections de traductions, nouvelles attaques.
