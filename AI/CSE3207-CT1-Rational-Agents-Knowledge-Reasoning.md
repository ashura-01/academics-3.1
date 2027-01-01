---
tags: [AI, CSE3207, class-test-1, agents, propositional-logic, FOL, resolution]
course: CSE 3207 - Introduction to Artificial Intelligence
test: "Class Test 1: Rational Agents, Knowledgebase & Reasoning"
textbook: "Russell & Norvig, AIMA, 4th Ed., 2021"
---

# CSE 3207 — Class Test 1: Rational Agents, Knowledgebase & Reasoning

> [!info] Scope
> Covers Chapter 1 (Intro to AI, Agents) and Chapter 2 Topics 2.1–2.5 (Propositional Logic inference, limitations of logical inference, First Order Logic syntax/semantics, Unification, Resolution, NL→FOL→CNF conversion, Resolution-Refutation).

---

## 1. Concepts to Learn Pre-Flight

Before the main material makes sense, be comfortable with these **prerequisites**:

- **Propositional connectives**: $\neg$ (not), $\land$ (and), $\lor$ (or), $\Rightarrow$ (implies), $\Leftrightarrow$ (if and only if)
- **Quantifiers**: $\forall$ (for all / universal), $\exists$ (there exists / existential)
- **What a clause is**: a disjunction ($\lor$) of literals, e.g. $P \lor \neg Q \lor R$
- **Conjunctive Normal Form (CNF)**: an expression that is an AND of clauses (each clause is an OR of literals)
- **Definite / Horn clause**: a clause with **exactly one positive literal** (used to write "rules": premises $\Rightarrow$ conclusion)
- **Literal**: an atomic sentence or its negation (positive or negative)
- **Entailment symbol** $\vDash$ : "KB $\vDash$ M" means *M can be derived/proved true from KB*
- **Substitution** (basic idea): replacing a variable with a term, e.g. $\{x/Karim\}$ means "substitute Karim for x"
- **Knowledge Base (KB)**: a set of sentences (facts + rules) that an agent believes to be true
- **TELL / ASK**: the two basic KB operations — TELL adds knowledge, ASK queries it

> [!tip] Why this matters
> Everything in Topics 2.1–2.5 (forward/backward chaining, FOL, unification, resolution) is built directly on these symbols and ideas. If any of the above feels shaky, revisit it first.

---

## 2. Concepts

### 2.1 What is AI? (Chapter 1)

- **Purpose**: AI attempts to **understand** and to **build** intelligent entities.
- **State of the Art** — domains where AI already performs well:
  - **Game playing**: Deep Blue vs Kasparov (1997), AlphaGo / AlphaGo Zero (2017, DeepMind)
  - **Autonomous control**: Mars rovers (NASA, ESA, China's Zhurong), robotic/self-driving vehicles
  - **Speech recognition & machine translation**: Alexa, Siri, ChatGPT, Claude, Gemini, DeepSeek
  - **Spam filtering & cybersecurity**: classifies billions of messages daily
  - **Recommender systems**: Amazon, Netflix, Spotify, YouTube
  - Also: logistics planning, medical diagnosis, geological survey, robotics, climate science
- **Risks & Benefits**: Human-level AI, Artificial General Intelligence (AGI), Artificial Superintelligence (ASI); "Gorilla problem", "King Midas problem" — is AI net-beneficial to humans?

#### AI's background disciplines
| | |
|---|---|
| Philosophy | Mathematics |
| Psychology | Economics |
| Linguistics | Neuroscience |
| Control theory | Computer Engineering |

#### Historical developments (timeline)
- 1940s/50s — simple circuit model of neurons
- **1956 — official birth of AI** at the Dartmouth Workshop
- 1980–present — knowledge-based systems (limited expert systems)
- 1986–present — new emergence of neural networks
- 1987–present — probabilistic reasoning & machine learning
- 1995–present — intelligent agent technology
- 2001–present — learning from large datasets
- 2011–present — deep learning

#### Four approaches to AI
1. **Systems that act like humans** → Turing Test
2. **Systems that think like humans** → experimental psychology (cognitive modelling)
3. **Systems that think rationally** → implementing laws of thought & logic
4. **Systems that act rationally** → rational behavior / **rational agents** ← *this course's main approach*

#### Subfields AI currently encompasses
Knowledge & reasoning · Problem-solving with informed search · Uncertainty management · Planning · Gaming problems · Learning · Communicating

---

### 2.2 Rational Agents (Chapter 1, Topic 1.2)

- **Agent**: anything that perceives its **environment** through **sensors** and acts upon it through **actuators**.
- **Agent ≈ Agent Program** (the program that implements the agent's behaviour).

![[attachments/agent_schema_diagram.jpg]]
*Basic agent schema: Sensors receive Percepts from the Environment → agent's internal program decides → Actuators perform Actions back on the Environment.*

#### Rational Agent — common attributes
- Chooses **actions** that **optimize expected performance**, given the **percept sequence** and **knowledge base** at the time.
- **Learns**: improves performance based on experience.
- Functions **autonomously**.

#### Basic types of agents / agent programs
1. **Simple reflex agents** — act only on the current percept (e.g. `VacuumCleaner001`)
2. **Model-based reflex agents** — maintain an internal model of the world (e.g. `GateMan77`)
3. **Goal-based agents** — act to achieve explicit goals (e.g. `Planner999`)
4. **Utility-based agents** — choose actions maximizing a utility function (e.g. `ChessMaster111`)

#### PEAS — Task environment specification for designing a rational agent
| Letter | Meaning |
|---|---|
| **P** | Performance measure |
| **E** | Environment of functioning |
| **A** | Actuators for acting upon the environment |
| **S** | Sensors to perceive the environment |

#### Major environment contrasts (memorize all 6 pairs — frequently tested!)
1. Fully Observable / Partially Observable
2. Deterministic / Stochastic
3. Episodic / Sequential
4. Static / Dynamic
5. Discrete / Continuous
6. Single Agent / Multiple agent

> [!example] Vacuum-world mini example
> - **Percepts**: `[1, Clean]`, `[2, Dirty]`, … i.e. `[Location, Status]`
> - **Actions**: `PickDirt`, `MoveToRight`, `Halt`, …
> - **Sensors**: Dirt finder, Location detector
> - **Actuators**: Suction pump, Locomotive
>
> Agent program (pseudocode):
> ```
> Function Agent1([Location, Status])
>     if Status = Dirty then Action ← PickDirt
>     else if Location = End then Action ← Halt
>     else Action ← MoveToRight
>     return Action
> ```

---

### 2.3 Propositional Logic (PL) & Inference — Topic 2.1

- **PL** is a language for representing Knowledge Bases (KBs) and for reasoning/inference/answering queries to KBs. It is one of the simplest such languages.
- **Inference** = deriving a new sentence from existing ones.
- **Assumptions used for working with PL here**:
  - KB contains only **definite Horn clauses** (representing rules and facts)
  - A **clause** = disjunction of literals; **definite** = exactly one positive literal
  - KB is in **conjunctive normal form (CNF)**, and is internally consistent

#### Forward chaining — "data driven"
> Query → data search → premise → conclusion → conclusion added to KB → data search → … until found or KB exhausted

#### Backward chaining — "goal oriented"
> Query → goal → conclusion → premise → subgoal → conclusion → premise → subgoal → backtracking → … until proved or KB exhausted

(Full worked examples for both are in **Section 3 — Math and Problem Solving** below.)

---

### 2.4 Limitations of Logical Inference — Topic 2.2

Demonstrated using a **goal-based logical agent** for a simplified *"Treasure Hunt: Find Gold avoiding Monsters"* problem (Wumpus-World-style):

- **Environment**: 4×4 grid; probability of a monster in any cell except [1,1] is > 0, independent across cells; gold hidden in some cells.
- **Notation**:
  - $A_{i,j}$ — the agent is in cell $[i,j]$
  - $\neg M_{i,j}$ — no monster is in $[i,j]$
  - $G_{i,j}$ — gold glitters in $[i,j]$
  - $S_{i,j}$ — smell of a monster is perceived in $[i,j]$
  - Example percept: $S_{i,j} \land \neg M_{i,j} \land \neg G_{i,j}$
  - Actions available: `MoveToRight`, `MoveUp`, `ShoutWow`, `CryAhh`, …

**Key takeaway (the "limitation")**: logical inference can sometimes only narrow possibilities down to a **disjunction** (e.g. "$M_{1,3}$ or $M_{2,2}$ or $M_{3,1}$ may hold, but the exact combination is uncertain!!!"). Plain resolution/simplification **cannot always resolve** which specific cell contains the danger — this is the fundamental limitation that motivates probabilistic reasoning later in the course.

---

### 2.5 First Order Logic (FOL) — Topic 2.3

- **Founded on PL**, but **more expressive** than PL.
- Well studied, formalized, mathematically analyzed; it **subsumes / underlies many other knowledge-representation languages**.

#### FOL Syntax (the structural grammar — very testable, see image below)

![[attachments/fol_syntax_grammar.jpg]]

Key vocabulary:
- **Term** — an object (or **Complex term** — a complicated/composed object)
- **Ground term** — a term **without any variable**
- A **Predicate** relates terms, e.g. `Father(x, y)`
- A **Function** maps terms to a term, e.g. `MotherOf(Rina)`

**Example syntactically correct FOL sentences:**
- $MotherOf(Rina) = Bina$
- $\forall x, y, z\ \big((Father(x,y) \land Father(y,z)) \Rightarrow Grandfather(x,z)\big)$

> [!tip] Exam technique
> You may be asked to analyze a sentence in **Top-Down** or **Bottom-Up** fashion against the grammar rules — i.e. show which grammar rule produces which part of the sentence.

#### FOL Semantics — Topic 2.3(c)

Semantics rules let us **interpret** sentences — i.e. find **truth values** or **matches** by fixing **substitutions / binding lists** (lists of "variable / term" pairs).

![[attachments/fol_semantics_kinship_example.jpg]]

**Kinship domain example:**
```
TELL(KB, { Father(Karim, Rahim),
           Father(Rahim, Selim),
           Father(Rahim, Halim),
           ∀x,y,z ((Father(x,y) ∧ Father(y,z)) ⇒ Grandfather(x,z)) })
```
1. `ASK(KB, Father(Rahim, Selim))` → *"Is Rahim the father of Selim?"* → Returns: **True**
2. `ASK(KB, ∃x,y Grandfather(x,y))` → *"Who are grandfather of whom?"* → Returns substitution: `{x/Karim, y/Selim, y/Halim}`

---

### 2.6 Unification & Resolution in FOL — Topic 2.4

- **Unification**: the process of making sentences **equal** using **substitution**.
- **Unifier**: a substitution that makes sentences equal.
- **Most General Unifier (mgu)**: a unifier which may have instances, but which is **not itself an instance of any other** unifier.
- **Basic idea**:
  - Different predicates or constants **do not match**.
  - A variable **matches** a term only if the term does **not contain** that variable itself (occurs-check).

#### Simplified UNIFY algorithm (assumptions)
- Two **same-predicate atomic sentences** are given in a set $S$.
- The algorithm returns the mgu, $\theta$.
- Can be applied repeatedly/chained for sets with more than 2 such sentences.

(Full worked trace of the algorithm is in Section 3.)

#### The Resolution Rule of FOL
From two clauses:
$$p_1 \lor p_2 \lor \dots \lor p_i \quad \text{and} \quad q_1 \lor q_2 \lor \dots \lor q_j$$
we resolve to get:
$$SUBST\big(\theta,\ p_1 \lor \dots \lor p_{k-1} \lor p_{k+1} \lor \dots \lor p_i \lor q_1 \lor \dots \lor q_{l-1} \lor q_{l+1} \lor \dots \lor q_j\big)$$
where $p_x, q_y$ are FOL literals (positive or negative), and $\theta$ is a substitution such that $\theta = UNIFY(p_k, \neg q_l)$.

---

### 2.7 Natural Language → FOL → CNF, and Resolution-Refutation — Topic 2.5

- **Resolution requires the KB to be in CNF**: every sentence must be a clause (disjunction of literals), with all clauses conjoined.
- Two big skills tested here:
  1. Converting an **English sentence** into a FOL sentence, then into **CNF**.
  2. Applying **Resolution** to **prove or disprove** a query against a CNF KB.

#### Steps to convert a FOL sentence to CNF
1. **Standardize variables** (use separate variable names for different quantifiers)
2. **Eliminate** $\Rightarrow$ and $\Leftrightarrow$, and move $\neg$ inward (De Morgan's laws, double negation)
3. **Skolemize** (replace existentially quantified variables with Skolem functions/constants of the universally-quantified variables that precede them)
4. **Drop all** $\forall$ **quantifiers** (everything left is implicitly universally quantified)
5. **Simplify** (distribute $\lor$ over $\land$ etc.) to reach pure CNF

#### Proving a query by Resolution-Refutation
1. **Negate** the query sentence and **add it to the KB**.
2. Convert that negation to **CNF** and add its clauses to the KB.
3. Apply the **Resolution rule repeatedly**, trying to derive the **empty clause** `[]` (a contradiction).
4. If `[] ` **is derived** → the original query is **proved True**.
5. If `[]` **cannot be derived** → the query is **False**.
   - This guarantee (that resolution will eventually find `[]` if the KB entails the query) is the **Resolution-Refutation completeness** of the KB.

(Full worked example — "Does Karim receive a gift?" — is in Section 3.)

---

## 3. Math and Problem Solving (Worked Examples)

### 3.1 Forward Chaining — fully worked example

**KB:**
$$A,\ B,\ C,\ D,\ P{\Rightarrow}Q,\ C{\land}L{\Rightarrow}P,\ D{\land}M{\Rightarrow}P,\ B{\land}L{\Rightarrow}M,\ A{\land}P{\Rightarrow}L,\ A{\land}B{\Rightarrow}L,\ A{\land}D{\Rightarrow}G,\ G{\land}B{\Rightarrow}C$$
**Query:** $KB \vDash M\,?$

![[attachments/forward_chaining_example_KB.jpg]]

**Execution (data-driven — search from known facts toward the goal):**

![[attachments/forward_chaining_solution.jpg]]

| Step | Reasoning | Result |
|---|---|---|
| i | M is not found directly in KB | — |
| ii | $A, B, A{\land}B{\Rightarrow}L$ | $\vDash L$ — **added to KB** |
| iii | $A, D, A{\land}D{\Rightarrow}G$ | $\vDash G$ — **added to KB** |
| iv | $B, L, B{\land}L{\Rightarrow}M$ | $\vDash M$ — **added to KB** |
| v | **M is found in KB** → query proved | ✅ |

---

### 3.2 Backward Chaining — fully worked example (same KB, same query)

**Characteristics**: goal-oriented — start from the query and work backward via subgoals, **backtracking** when a branch fails.

![[attachments/backward_chaining_kb.jpg]]

**Execution trace:**

![[attachments/backward_chaining_solution.jpg]]

```
1.  ? M
2.  B ∧ L ⇒ M, Found in KB
3.  ? B ∧ L
4.  ? B         ? L
5.  B, Found in KB
6.  ? L
7.  A ∧ P ⇒ L, Found in KB; Alternatives are there
8.  ? A ∧ P
9.  ? A         ? P
10. A, Found in KB
11. ? P
12. C ∧ L ⇒ P, Found in KB; Alternatives are there
13. ? C ∧ L
14. ? C         ? L
15. C, Found in KB
16. ? L    [Backtrack needed; See step 6]
```

Backtracking to the **other alternative** at step 7 ($D \land M \Rightarrow P$) and step 12 ($D \land M \Rightarrow P$):

![[attachments/backward_chaining_solution_part2.jpg]]

```
12₁. D ∧ M ⇒ P, Found in KB
13₁. ? D ∧ M
14₁. ? D        ? M
15₁. D, Found in KB
16₁. ? M    [Backtrack needed; See step 1 — CIRCULAR, abandon this branch]

 7₁. A ∧ B ⇒ L, Found in KB
 8₁. ? A ∧ B
 9₁. ? A        ? B
10₁. A, Found in KB
11₁. B, Found in KB

[Proved] ✅
```

> [!warning] Key exam point
> Backward chaining must **backtrack and try alternative rules** whenever a branch cannot be closed (here: step 16 forces backtracking all the way to find an alternative route to prove L, since $C \land L \Rightarrow P$ led to a dead/circular end).

---

### 3.3 Limitations of Logical Inference — "Find Gold avoiding Monsters" full derivation

**Problem setup:**

![[attachments/gold_hunt_problem_setup.jpg]]

**Initial KB:**
1. $S_{i,j} \Leftrightarrow M_{i-1,j} \lor M_{i+1,j} \lor M_{i,j-1} \lor M_{i,j+1}$
2. $(i \geq 1) \land (j \geq 1) \land (i \leq 4) \land (j \leq 4)$
3. $\neg M_{1,1} \land \neg S_{1,1} \land \neg G_{1,1}$
4. $A_{1,1}$  *(+ an inference engine)*

**Reasoning (deriving that [2,1] and [1,2] are safe):**

![[attachments/gold_hunt_inference_derivation.jpg]]

| Step | Derivation | Justification |
|---|---|---|
| T1 | $\neg S_{1,1}$ (similarly $\neg M_{1,1}, \neg G_{1,1}$) | Simplification; 3 |
| T2 | $S_{1,1} \Leftrightarrow M_{2,1} \lor M_{1,2}$ | 1, 2, T1 |
| T3 | $(S_{1,1}{\Rightarrow}M_{2,1}{\lor}M_{1,2}) \land (M_{2,1}{\lor}M_{1,2}{\Rightarrow}S_{1,1})$ | Elimination of $\Leftrightarrow$ |
| T4 | $M_{2,1} \lor M_{1,2} \Rightarrow S_{1,1}$ | Simplification; T3 |
| T5 | $\neg S_{1,1} \Rightarrow \neg(M_{2,1} \lor M_{1,2})$ | Contrapositive; T4 |
| T6 | $\neg(M_{2,1} \lor M_{1,2})$ | Modus ponens; T1, T5 |
| T7 | $\neg M_{2,1} \land \neg M_{1,2}$ | De Morgan's Law; T6 |

→ So we get $\neg M_{2,1}$ and $\neg M_{1,2}$ by Simplification of T7.

**Decision step — moving into the grid:**

![[attachments/gold_hunt_decision_step.jpg]]

- Add 5. $\neg M_{2,1}$ and 6. $\neg M_{1,2}$ to KB.
- **Decision: Safe to move right or up.** Action taken: `MoveToRight` → agent now at $A_{2,1}$.
- New percept (suppose): $S_{2,1} \land \neg M_{2,1} \land \neg G_{2,1}$
- Result of further reasoning (self-study): $S_{2,1}$ and $M_{2,2} \lor M_{3,1}$

**Where the limitation shows up:**

![[attachments/gold_hunt_uncertainty_limitation.jpg]]

- Taking further actions (`MoveToLeft`, `MoveUp`) and a new percept $S_{1,2} \land \neg M_{1,2} \land \neg G_{1,2}$ gives: $S_{1,2}$ and $M_{2,2} \lor M_{1,3}$
- **Combining both disjunctions**: $M_{1,3}$ or $M_{2,2}$ or $M_{3,1}$ **may hold, but the exact combination is uncertain!!!**
- ⚠️ This is the **limitation**: plain logical inference (simplification/resolution) cannot pin down *which* of the three cells actually has the monster — it only narrows down possibilities to a disjunction. **"What to do next?"** requires reasoning beyond pure logical inference (e.g. probability).

---

### 3.4 FOL Syntax — worked analysis examples

- $MotherOf(Rina) = Bina$ → syntactically correct (Term `MotherOf(Rina)` = Term `Bina`, via rule `AtomicSentence → Term = Term`)
- $\forall x,y,z\ ((Father(x,y) \land Father(y,z)) \Rightarrow Grandfather(x,z))$ → syntactically correct (built via `Quantifier Variable,Variable,Variable Sentence`, where the inner Sentence is `Sentence Connective Sentence` using $\Rightarrow$, and each atomic piece is `Predicate(Term, Term)`)

*(Practice: try deriving each of the above Top-Down from `Sentence` and Bottom-Up from the terminal symbols, using the grammar table in Section 2.5.)*

---

### 3.5 Unification — worked trace of the UNIFY algorithm

**Goal:** Unify the set $S = \{P1(\text{"Km"}, x, y),\ P1(z, u, F1(z))\}$

![[attachments/unify_algorithm_example.jpg]]

| Step | $\theta$ | $SUBST(\theta, S)$ |
|---|---|---|
| 1 | $\theta = \{\}$ | $S$ (unchanged) |
| 2 | $\theta = \{z/\text{"Km"}\}$ | $\{P1(\text{"Km"}, x, y),\ P1(\text{"Km"}, u, F1(\text{"Km"}))\}$ |
| 3 | $\theta = \{z/\text{"Km"},\ x/u\}$ | $\{P1(\text{"Km"}, u, y),\ P1(\text{"Km"}, u, F1(\text{"Km"}))\}$ |
| 4 | $\theta = \{z/\text{"Km"},\ x/u,\ y/F1(\text{"Km"})\}$ | $\{P1(\text{"Km"}, u, F1(\text{"Km"}))\}$ → **only 1 element → terminate**; this $\theta$ is the **mgu**. |

**Major steps of the algorithm (general form):**
1. Set $\theta = \{\}$.
2. If $SUBST(\theta, S)$ has only one element, **stop** — $\theta$ is the mgu. Otherwise find the first **disagreeing pair** of $SUBST(\theta, S)$.
3. If the disagreeing pair has a variable $v$ and a term $t$ where $v$ does **not occur in** $t$ → set $\theta = \theta \cup \{v/t\}$ and go to step 2. Otherwise **stop**: $S$ is **not unifiable**.

---

### 3.6 Resolution Rule — worked example

$$P1(x) \lor P5(\text{"Km"}, x) \lor P3(y)$$
$$\neg P4(\text{"Sm"}, z) \lor \neg P5(\text{"Km"}, \text{"Rm"}) \lor P6(\text{"Hm"})$$

Unifying $P5(\text{"Km"}, x)$ with $\neg P5(\text{"Km"}, \text{"Rm"})$ gives $\theta = \{x/\text{"Rm"}\}$, resolving to:

$$P1(\text{"Rm"}) \lor P3(y) \lor \neg P4(\text{"Sm"}, z) \lor P6(\text{"Hm"})$$

![[attachments/fol_resolution_rule_example.jpg]]

---

### 3.7 Full worked example: English → FOL → CNF → Resolution-Refutation

**Natural-language KB:**
1. Every guest receives at least one gift.
2. Karim is a guest.

**Step 1 — KB in FOL:**
1. $\forall x\ (Guest(x) \Rightarrow \exists y\ (Gift(y) \land Receives(x,y)))$
2. $Guest(Karim)$

**Step 2 — Convert to CNF:**

![[attachments/fol_to_cnf_conversion_steps.jpg]]

| Stage | Result |
|---|---|
| I. Standardize variables | (already distinct: $x, y$) |
| II. Eliminate $\Rightarrow,\Leftrightarrow$; move $\neg$ inward | $\forall x\ (\neg Guest(x) \lor (\exists y(Gift(y) \land Receives(x,y))))$ |
| III. Skolemize ($y \to GiftFor(x)$) | $\forall x\ (\neg Guest(x) \lor (Gift(GiftFor(x)) \land Receives(x, GiftFor(x))))$ |
| IV. Drop all $\forall$ | $\neg Guest(x) \lor (Gift(GiftFor(x)) \land Receives(x, GiftFor(x)))$ |
| V. Simplify (distribute) | $(\neg Guest(x) \lor Gift(GiftFor(x))) \land (\neg Guest(x) \lor Receives(x, GiftFor(x)))$ |

**KB in CNF of FOL:**
1. $\neg Guest(x) \lor Gift(GiftFor(x))$
2. $\neg Guest(x) \lor Receives(x, GiftFor(x))$
3. $Guest(Karim)$

**Step 3 — Query:** *Does Karim receive a gift?* → $\exists x\ (Gift(x) \land Receives(Karim, x))$

![[attachments/resolution_refutation_principle.jpg]]

To prove it: negate the query, convert to CNF, add to KB, and try to derive the **empty clause `[]`** via Resolution (Resolution-Refutation).

**Step 4 — Negate & convert the query:**

![[attachments/query_negation_conversion.jpg]]

| Stage | Result |
|---|---|
| i. Negate | $\neg(\exists x (Gift(x) \land Receives(Karim,x)))$ |
| ii. Move $\neg$ inward | $\forall x\ \neg(Gift(x) \land Receives(Karim,x))$ |
| iii. De Morgan | $\forall x\ (\neg Gift(x) \lor \neg Receives(Karim,x))$ |
| iv. Drop $\forall$ | $\neg Gift(x) \lor \neg Receives(Karim,x)$ |

**KB after adding negated query** (renamed variable $y$ to avoid clash):
1. $\neg Guest(x) \lor Gift(GiftFor(x))$
2. $\neg Guest(x) \lor Receives(x, GiftFor(x))$
3. $Guest(Karim)$
- T1. $\neg Gift(y) \lor \neg Receives(Karim, y)$

**Step 5 — Full resolution-refutation proof:**

![[attachments/resolution_refutation_full_proof.jpg]]

| # | Resolving | $\theta$ | Result |
|---|---|---|---|
| I | T1 & 1 | $\{y/GiftFor(x)\}$ | T2. $\neg Guest(x) \lor \neg Receives(Karim, GiftFor(x))$ |
| II | T1 & 2 | $\{x/Karim, y/GiftFor(Karim)\}$ | T3. $\neg Guest(Karim) \lor \neg Gift(GiftFor(Karim))$ |
| III | T2 & 2 | $\{x/Karim\}$ | T4. $\neg Guest(Karim)$ |
| IV | T2 & 3 | $\{x/Karim\}$ | T5. $\neg Receives(Karim, GiftFor(Karim))$ |
| V | ~~T3 & 1~~ | — | *(abandoned branch)* |
| VI | T3 & 3 | $\{\}$ | T7. $\neg Gift(GiftFor(Karim))$ |
| VII | **T4 & 3** | $\{\}$ | **`[]` — empty clause!** |

✅ Since the **empty clause `[]` is derived**, the query is **proved True**:
**"Yes, Karim receives a gift."**

---

## 4. Descriptive Information

### Course & test details
- **Course**: CSE 3207, Introduction to Artificial Intelligence, Spring 2026
- **Main textbook**: S. J. Russell, P. Norvig, *Artificial Intelligence: A Modern Approach*, Pearson, 4th Edition, 2021 (supplementary material at aima.cs.berkeley.edu)
- **Class Test 1**: Marks 10, Time 25 minutes — topic coverage: Rational Agents, Knowledgebase & Reasoning (roughly 4 questions of 2+3+2+3 marks in most sample sets)

### CT1 Outline — the 11 official question types to prepare for
1. Explain various aspects of the Agent concept with examples.
2. What are the characteristics of a rational agent?
3. Describe important concerns about the Environment for designing a rational agent.
4. Characterize and explain with examples Forward and Backward chaining algorithms with respect to inference in PL.
5. Give an illustrative example of limitations of logical inference.
6. Describe the syntactic rules of First Order Logic (FOL).
7. Express with an example the semantics of a query to knowledgebase in FOL.
8. How do you explain unification? Demonstrate the execution of the major steps of the simplified UNIFY algorithm using an example.
9. Explain with a suitable example the steps of conversion of a natural language sentence to a sentence in CNF of FOL.
10. State the resolution principle and demonstrate its application in proving the truth of a query to a KB in CNF of FOL.
11. Explain the resolution-refutation completeness with respect to a KB in CNF of FOL.

> [!success] Cross-reference
> Every one of these 11 outline items is answered somewhere in Sections 2 and 3 above — use this list as a self-test checklist before the exam.

### Additional sample questions seen in CT1-Samples (good extra practice, not fully solved above)
- Prove or disprove $\exists x(Mat(x) \land Tk(Hab,x))$ from: `Std(Hab)`, `Mat(MatFor(y)) ∨ ¬Std(y)`, `¬Std(y) ∨ Tk(y, MatFor(y))` — using **Resolution**.
- Convert $\forall x (Std(x) \land Tk(x, CSE1203) \Leftrightarrow CStd(x))$ into CNF.
- Resolve $P2(\text{"Bt"}, \text{"Rt"})$ from `P1(y, F1(x)) ∨ P2(y, u)`, `¬P1("Bt", z) ∨ P3(u, F2(x))`, `¬P3("Rt", v)` (standardized variables).
- Derive the most general unifier for $S = \{P1(F2(\text{"Mk"}), z, \text{"Bl"}, u),\ P1(y, \text{"Rd"}, x, F3(z))\}$.
- Convert to CNF of FOL: *"A student of the department of EEE must take EEE1101 and PHY1201."*

### Historical/contextual trivia (good for short-answer "explain with examples" questions)
- IBM's share price rose by **USD 18 billion** after Deep Blue's 1997 win.
- The Dartmouth Workshop (summer **1956**) is considered AI's official birth.
- The 4 classic "approaches to AI" map directly onto different historical research programs (Turing Test ↔ "act like humans"; cognitive modelling ↔ "think like humans"; logic ↔ "think rationally"; agents ↔ "act rationally" — the modern dominant paradigm).

### Quick-reference symbol cheat-sheet
| Symbol | Meaning |
|---|---|
| $\neg$ | not |
| $\land$ | and |
| $\lor$ | or |
| $\Rightarrow$ | implies |
| $\Leftrightarrow$ | if and only if |
| $\forall$ | for all |
| $\exists$ | there exists |
| $\vDash$ | entails / "is proved true from" |
| $\theta$ | a substitution |
| `[]` | the empty clause (a derived contradiction) |

