<!--
title: "MemPalace Viewer: Walking Through an AI's Memory in 3D"
date: 2026-08-29
tags: [ai, threejs, react, visualisation, opensource]
-->

> *This post was written with AI assistance. The ideas and the work are mine; the words were shaped collaboratively with an AI writing partner.*

# MemPalace Viewer: Walking Through an AI's Memory in 3D

![MemPalace Viewer](https://raw.githubusercontent.com/yusufk/mempalace-viewer/main/screenshot.png)

I've cycled through a lot of approaches to giving my AI assistant a memory. Plain RAG, vector stores, sharing my Obsidian vault, and eventually [MemPalace](https://github.com/milla-jovovich/mempalace), an open-source system that stores memories in a "memory palace." My assistant, JARVIS (and its always-on counterpart, FRIDAY), now has close to 2,000 memories in there.

After living with it for a while, I got curious. What does all that memory actually *look* like? So I built a 3D viewer to find out.

## The metaphor, made literal

The memory palace technique is ancient. You assign each memory to a location in an imagined building, then mentally walk through it to recall them. MemPalace takes the metaphor seriously: **wings** for projects, **rooms** for categories, **drawers** for individual memories.

The viewer makes it literal. It renders the palace as a 3D wireframe mansion you can fly around. Click a drawer to read the memory inside, search semantically and watch matches light up, toggle whole wings on and off. Every three wings get their own floor, connected by curved staircases. It's the same `~/.mempalace/palace` database my agents read and write every day, and the viewer is strictly read-only, just a window onto it.

## What you see

A blueprint aesthetic: dark background, cyan wireframes, fog, a grid floor. Wings are building sections, rooms are spaces within them, memories are small cubes. Type a search query and matching drawers glow while the results list in a side panel, so you can *see* how semantically related memories cluster across different parts of the house.

There's something quietly revealing about it. Patterns show up that you'd never notice scrolling a database: which projects have sprawled into dozens of rooms, where memories about completely different things turn out to sit close together.

## How it's built

```
React + Three.js  -->  Python API  -->  MemPalace (ChromaDB)
   frontend             read-only         ~/.mempalace/palace
```

- **Frontend**: React + Three.js via [@react-three/fiber](https://github.com/pmndrs/react-three-fiber) and [drei](https://github.com/pmndrs/drei)
- **API**: a small Python HTTP server that reads structure, drawer contents, and semantic-search results straight from the palace
- **Data**: whatever `mempalace mine` has filed away

The API surface is deliberately tiny (stats, structure, drawers, search) because the palace itself does the heavy lifting.

## Running it

```bash
git clone https://github.com/yusufk/mempalace-viewer
cd mempalace-viewer
npm install
python api/server.py &   # reads ~/.mempalace/palace by default
npm run dev
```

Then open `http://localhost:5173`. You'll need a mined MemPalace to look at. Point it elsewhere with `PALACE_PATH=/path/to/palace`.

## Links

- [MemPalace Viewer on GitHub](https://github.com/yusufk/mempalace-viewer)
- [MemPalace](https://github.com/milla-jovovich/mempalace), the memory system it visualises

#ai #threejs #react #visualisation #opensource
