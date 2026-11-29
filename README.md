# Sistema de gestión clínica con IA local

TFG del Grado en Ingeniería Informática · Escola Universitària Gimbernat · Curso 2026-27
Autora: Fernanda Beatriz Osorio Campos

## Descripción
Sistema de gestión clínica para un centro veterinario que funciona íntegramente en local (Mac mini M2), sin conexión a internet. Incluye:
- Gestión de propietarios, pacientes, visitas e historial clínico.
- Transcripción local del audio de la consulta (Whisper).
- Generación de un borrador de ficha SOAP con un modelo de lenguaje abierto ejecutado en local.
- Resumen del historial con alertas antes de la consulta (RAG con ChromaDB).
- Borrado definitivo del audio al guardar la ficha.

## Tecnologías
Python 3.12 · FastAPI · SQLite · HTML/CSS/JavaScript · whisper.cpp · llama.cpp / Ollama · ChromaDB

## Privacidad
Este repositorio no contiene datos reales. Durante el desarrollo solo se usan historiales ficticios.

## Estado
En fase de análisis.
