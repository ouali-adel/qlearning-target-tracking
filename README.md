# Q-Learning Target Tracking

## 🇫🇷 Description (Français)

Ce projet implémente un **agent intelligent basé sur le Q-learning** qui apprend à **trouver et suivre une cible mobile** dans une grille 2D.  
La cible (agent rouge) se déplace de manière **aléatoire avec des probabilités définies**, tandis que l’agent vert apprend une stratégie optimale grâce à l’apprentissage par renforcement.

---

## 🎯 Objectif du projet

- Simuler un environnement discret (grille 2D)
- Implémenter un agent qui apprend par **Q-learning**
- Permettre à l’agent de :
  - Trouver la cible
  - La suivre sur plusieurs pas de temps
- Étudier la **convergence** de l’apprentissage à l’aide :
  - de la récompense moyenne
  - du nombre de contacts (hits)

---

## 🧠 Principe de la méthode

- **État** :  
  \[
  s = (x_{vert}, y_{vert}, x_{rouge}, y_{rouge})
  \]

- **Actions** :  
  Haut, Bas, Gauche, Droite

- **Fonction de récompense** :
  - +10 : premier contact avec la cible  
  - +2 : suivi continu de la cible  
  - -0.1 : absence de contact

- **Politique** : ε-greedy  
- **Mise à jour Q-learning** :
  \[
  Q(s,a) \leftarrow Q(s,a) + \alpha [r + \gamma \max Q(s',a') - Q(s,a)]
  \]

---

## ⚙️ Paramètres principaux

- Taille de la grille : 20 × 20  
- Nombre d’épisodes :  
  \[
  n = 2^{nSimPow} + window + 1
  \]
- Nombre de steps par épisode : 200–300  
- α = 0.1  
- γ = 0.95  
- ε = 0.2  

---

## 📊 Résultats

- Augmentation progressive du **reward moyen**
- Augmentation du nombre de **hits**
- Convergence observée grâce à :
  - la moyenne glissante
  - l’échantillonnage log2

Ces résultats montrent que l’agent apprend efficacement à suivre une cible mobile malgré l’aléatoire de ses déplacements.

---

## 🧪 Contenu du dépôt

- `code_projet_AdelOuali.ipynb` : Notebook principal contenant :
  - la simulation
  - l’algorithme Q-learning
  - les visualisations
  - l’analyse des résultats

---

## 🚀 Exemples d’applications réelles

- Robots de surveillance  
- Drones de suivi (follow-me)  
- Véhicules autonomes  
- Robots logistiques en entrepôt  

---

## 👤 Auteur

**Ouali Adel**  
Projet académique – Apprentissage par renforcement (Q-learning)

---

## ✅ Remarque

Ce projet est basé sur un **Q-learning tabulaire**, adapté aux grilles de petite à moyenne taille.  



---

# 🇬🇧 Description (English)

This project implements an **intelligent agent based on Q-learning** that learns to **locate and track a moving target** in a 2D grid environment.  
The target (red agent) moves **stochastically with predefined probabilities**, while the learning agent (green agent) learns an optimal strategy through reinforcement learning.

---

## 🎯 Project Objective

- Simulate a discrete environment (2D grid)
- Implement a learning agent based on **Q-learning**
- Enable the agent to:
  - Locate the target
  - Track it over multiple time steps
- Study the **convergence** of learning using:
  - mean reward
  - number of contacts (hits)

---

## 🧠 Method Principle

- **State**:  
  \[
  s = (x_{green}, y_{green}, x_{red}, y_{red})
  \]

- **Actions**:  
  Up, Down, Left, Right

- **Reward Function**:
  - +10: first contact with the target  
  - +2: continuous tracking  
  - -0.1: no contact

- **Policy**: ε-greedy  
- **Q-learning Update**:
\[
  Q(s,a) \leftarrow Q(s,a) + \alpha [r + \gamma \max Q(s',a') - Q(s,a)]
  \]

---

## ⚙️ Main Parameters

- Grid size: 20 × 20  
- Number of episodes:  
  \[
  n = 2^{nSimPow} + window + 1
  \]
- Steps per episode: 200–300  
- α = 0.1  
- γ = 0.95  
- ε = 0.2  

---

## 📊 Results

- Progressive increase of the **mean reward**
- Increase in the number of **hits**
- Convergence observed using:
  - moving average
  - log2 sampling

These results show that the agent successfully learns how to track a moving target despite its random motion.

---

## 🧪 Repository Content

- `code_projet_AdelOuali.ipynb`: Main notebook containing:
  - the simulation
  - the Q-learning algorithm
  - visualizations
  - results analysis

---

## 🚀 Real-World Applications

- Surveillance robots  
- Follow-me drones  
- Autonomous vehicles  
- Warehouse logistics robots  

---

## 👤 Author

**Ouali Adel**  
Academic project – Reinforcement Learning (Q-learning)

---

## ✅ Note

This project is based on **tabular Q-learning**, suitable for small to medium grid environments.  

  
