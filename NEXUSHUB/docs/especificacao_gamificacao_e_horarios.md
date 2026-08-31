# Especificação Detalhada: Gamificação & Gestão de Horários no NEXUS HUB

Este documento detalha o funcionamento, regras de negócio e arquitetura técnica das funcionalidades de **Gamificação Avançada** e do futuro **Módulo de Quadro de Horários & Sugestão de Matrícula**.

---

## 🏆 Part I: Módulo de Gamificação Avançada

### 1. Estrutura de Páginas e Navegação (Frontend)

Para uma experiência imersiva e clara, a gamificação será distribuída em 3 frentes no sistema:

1. **Página Dedicada (`/gamificacao` ou `/conquistas`):**
   - **Central de Conquistas:** Exibição da barra de nível atual (XP acumulado vs. necessário para o próximo nível), resumo de estatísticas acadêmicas e lista completa de *badges* (desbloqueadas e bloqueadas com dicas de como obter).
   - **Leaderboard / Ranking:** Tabela classificatória interativa com pódio (Top 3) e filtros por *Geral do Campus*, *Por Curso/Departamento* e *Por Semestre*.
   - **Extrato de XP:** Histórico cronológico detalhando a origem de cada ponto obtido (ex.: `+150 XP - Presença na Semana de Tecnologia`, `+500 XP - Projeto de Iniciação Científica Aprovado`).

2. **Integração no Perfil do Usuário (`/perfil`):**
   - Exibição de um *widget* resumido no perfil público do estudante com a foto/avatar, o nível atual (ex.: *Nível 8: Titã dos Algoritmos*), o total de XP e as 3 badges de maior destaque selecionadas pelo usuário.

3. **Painel de Gestão Admin (`/admin?tab=gamification`):**
   - Aba exclusiva para Administradores e Coordenadores gerenciarem valores de XP, criarem novas conquistas e moderarem concessões manuais de pontos extraordinários.

---

### 2. Quem Define o XP e as Badges?

* **Regras Padrão Globais (Automáticas):** O sistema vem pré-configurado com regras automáticas acionadas por eventos do backend (Event-Driven Architecture):
  - Inscrição e presença confirmada em evento: **150 XP**
  - Solicitação aceita em projeto de pesquisa/extensão: **500 XP**
  - Cadastro de publicação/artigo: **300 XP**
  - Conclusão completa do perfil acadêmico: **100 XP**

* **Gestão Administrativa (Customizável):** Coordenadores de curso e Administradores da instituição podem ajustar os multiplicadores de XP e criar eventos promocionais (ex.: *Semana Acadêmica com XP em Dobro*) diretamente no painel administrativo.

---

### 3. Tabela de 20 Níveis Acadêmicos

A progressão segue uma curva exponencial suave para recompensar o engajamento contínuo:

| Nível | Título Generico | XP Necessário (Acumulado) | Benefício / Distintivo |
| :---: | :--- | :---: | :--- |
| **1** | Calouro Entusiasta | 0 XP | Moldura Bronze Básica |
| **2** | Explorador de Campus | 200 XP | Liberação de avatares padrão |
| **3** | Aprendiz de Laboratório | 500 XP | Badge: *Primeiros Passos* |
| **4** | Participante Ativo | 900 XP | Destaque no mural de grupos |
| **5** | Pesquisador em Formação | 1.400 XP | Moldura Prata |
| **6** | Integrante de Projeto | 2.000 XP | Destaque na busca de vagas |
| **7** | Colaborador Universitário | 2.700 XP | Badge: *Membro Dedicado* |
| **8** | Articulador Acadêmico | 3.500 XP | Moldura Ouro |
| **9** | Mentor de Calouros | 4.400 XP | Permissão para organizar grupos |
| **10** | Destaque Semestral | 5.400 XP | Selo de Reconhecimento no Perfil |
| **11** | Veterano Notável | 6.500 XP | Moldura Platina |
| **12** | Monitor Experiente | 7.700 XP | Destaque em seleções de bolsas |
| **13** | Cientista Promissor | 9.000 XP | Badge: *Mente Brilhante* |
| **14** | Líder de Extensão | 10.400 XP | Moldura Diamante |
| **15** | Embaixador do Campus | 11.900 XP | Ícone de Perfil Especial |
| **16** | Mestre do Conhecimento | 13.500 XP | Moldura Mestre |
| **17** | Pilar do Laboratório | 15.200 XP | Destaque VIP no Leaderboard |
| **18** | Prodígio Acadêmico | 17.000 XP | Badge: *Lenda Universitária* |
| **19** | Titã Universitário | 19.000 XP | Moldura Lendária Animada |
| **20** | Ícone do NEXUS HUB | 21.500 XP | Troféu de Ouro Permanente no Perfil |

---

### 4. Badges Dinâmicas por Curso

As badges se adaptam ao contexto do curso do estudante cadastrado em seu perfil:

```mermaid
graph LR
    System[Conquista Base: 'Dominador de Códigos / Escrita'] --> CheckCourse{Curso do Aluno}
    CheckCourse -->|Computação| CC["Bug Hunter Master 🐛"]
    CheckCourse -->|Direito| DR["Jurisconsulto Ilustre ⚖️"]
    CheckCourse -->|Medicina| MD["Diagnóstico Certeiro 🩺"]
    CheckCourse -->|Engenharia| EG["Mestre Estrutural 🏗️"]
    CheckCourse -->|Outros| GE["Especialista Acadêmico 🎓"]
```

#### Exemplos de Títulos Adaptativos:

| Categoria de Ação | Ciência da Computação / TI | Direito | Medicina / Enfermagem | Engenharia |
| :--- | :--- | :--- | :--- | :--- |
| **1ª Publicação** | *Compilador Humano* 💻 | *Orador do Tribunal* 📜 | *Guardião do Juramento* 🩺 | *Calculador Supremo* 📐 |
| **Monitorei/Ajudei** | *Stack Overflow Vivo* 🧠 | *Doutrinador Acadêmico* ⚖️ | *Anatomista Chefe* 🫀 | *Viga Mestra* 🧱 |
| **100% de Presença** | *Uptime 99.9%* ⚡ | *Sessão Plenária Completa* 🏛️ | *Plantão Impecável* 🏥 | *Eficiência 100%* ⚙️ |
| **Projeto de Pesquisa**| *Algoritmo de Ouro* 🚀 | *Jurisprudência Viva* 🏛️ | *Pesquisador da Cura* 🔬 | *Inovação Tecnológica* 💡 |

---

## 🗓️ Part II: Módulo de Horários & Sugestão de Matrícula (Futuro)

### 1. Visão Geral e Propósito
Permitir que o aluno monte sua grade semanal manualmente ou via importação, acompanhe suas métricas de carga horária semanal e receba sugestões inteligentes de disciplinas para se matricular no próximo semestre.

---

### 2. Funcionalidades Principais

1. **Grade Semanal Interativa (Calendário de Aulas):**
   - Visualização visual dos dias da semana (Segunda a Sábado) e horários (Manhã, Tarde, Noite).
   - Cadastro manual de disciplinas com código, nome, professor, sala e cor personalizada.
   - Detecção automática de **choque de horários**.

2. **Métricas de Desempenho e Carga Horária:**
   - Total de horas semanais em sala de aula.
   - Gráfico de distribuição por dia da semana (identificando dias sobrecarregados).
   - Indicador de horário livre vs. tempo de estudo necessário.

3. **Algoritmo de Sugestão de Matrícula:**
   - O aluno informa as disciplinas já cursadas e seu horário de preferência (ex.: *Apenas turno Matutino*).
   - O sistema analisa a grade de oferta do curso e sugere a combinação ideal de disciplinas que:
     - Evita choques de horários.
     - Maximiza o cumprimento de pré-requisitos pendentes.
     - Respeita o limite mínimo e máximo de créditos permitidos.

---

### 3. Modelo de Dados Proposto (Visão Geral de Entidades)

```mermaid
erDiagram
    HUMAN ||--o{ STUDENT_SCHEDULE : owns
    STUDENT_SCHEDULE ||--o{ SCHEDULE_SLOT : contains
    COURSE_OFFERING ||--o{ SCHEDULE_SLOT : schedules
    COURSE ||--o{ COURSE_OFFERING : offers

    STUDENT_SCHEDULE {
        uuid id
        string semester
        boolean is_active
    }

    SCHEDULE_SLOT {
        uuid id
        string day_of_week
        time start_time
        time end_time
        string classroom
        string course_name
    }
```

---

## 🚀 Próximos Passos
1. Atualizar a branch `feature/gamificacao-plano` com esta documentação detalhada.
2. Iniciar a criação das entidades Java Spring Boot para Gamificação (`ScoreTransaction`, `Achievement`, `HumanAchievement`).
