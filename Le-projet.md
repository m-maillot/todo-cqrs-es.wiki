Je vais commencer par définir le projet à mettre en place. Je vais donc me baser sur une application ToDo classique comme c'est souvent le cas pour ce genre de projet 🙂

# Fonctionnalités

L'application va permettre dans un premier temps :

 - Ajouter une ToDo (titre + description)
 - Supprimer une ToDo
 - Editer une ToDo (titre + description)

On ajoutera au fur et à mesure des fonctionnalités, comme :

 - Mettre une deadline
 - Affecter la ToDo à quelqu'un
 - Marquer la ToDo comme teminée
 - Supprimer une liste de ToDo (batch)

Et possiblement d'autres fonctionnalités qui me viendront en tête d'ici là 🙂

# Architecture

La projet sera une application Web classique. Il y aura 2 sous projet, à savoir un backend et un frontend. 

Le backend sera assuré par [Nest.js](https://www.nestjs.com). Bien qu'étant un grand fan de Kotlin, je préfère m'appuyer sur un projet facilitant la tâche dans un premier temps. Et qui sait, peut être reproduire le projet en Kotlin avec [Ktor](https://ktor.io/) 😉

**Pourquoi ne pas utiliser Spring Boot ?**

J'ai hésité un moment et fait quelques POC de projet en Kotlin avec Spring Boot. Spring Boot n'étant pas optimisé pour Kotlin, au niveau syntaxique, je n'aimais pas l'écriture qui en résultait. Je préfère donc utiliser une autre solution qui me permet de progresser en même temps sur du TypeScript.

Le frontend sera propulsé par Angular. C'est un framework que je n'ai jamais utilisé. C'est l'occasion pour moi de m'y former avec un projet très simple.