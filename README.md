<div align="center">

# 🌱 MindUp

**Aplicativo mobile Android para suporte de urgências psicológicas no ambiente escolar**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Platform](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/linguagem-Java-007396?logo=java&logoColor=white)
![Firebase](https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black)

</div>

---

## 📖 Sobre o projeto

O **MindUp** é uma aplicação mobile Android desenvolvida como projeto final do curso de **Tecnologia em Desenvolvimento de Sistemas** do **Centro Universitário Católico Salesiano Auxilium (UniSALESIANO)**, em Araçatuba/SP.

A aplicação tem como objetivo apoiar profissionais (psicólogos, orientadores e coordenadores) na **identificação, localização e atendimento de alunos em situação de urgência psicológica** dentro do ambiente escolar, utilizando a tecnologia como ponte entre quem precisa de ajuda e quem pode oferecê-la.

### 🎯 Problema que resolve

Atualmente, mesmo com profissionais disponíveis nas escolas, não há um canal eficiente que permita identificar rapidamente alunos em sofrimento emocional. Casos de vulnerabilidade muitas vezes não são percebidos a tempo, e os métodos atuais não permitem um acionamento rápido em momentos críticos. O MindUp oferece um **botão de pânico** e um **chat em tempo real** para encurtar essa distância.

---

## ✨ Funcionalidades

- 🔐 **Autenticação segura** de usuários (alunos, auxiliares e coordenadores)
- 🆘 **Botão de pânico (SOS)** com seleção do nível de emergência
- 💬 **Chat em tempo real** entre alunos e auxiliares
- 🔔 **Notificações push** para auxiliares disponíveis quando um SOS é acionado
- ✅ **Controle de disponibilidade** dos auxiliares para atendimento
- 📋 **Histórico de mensagens** persistido em nuvem
- 👨‍💼 **Painel administrativo** para coordenadores

---

## 🏗️ Arquitetura

O sistema segue uma arquitetura em camadas dentro do app Android, com **acesso direto ao Firebase via SDK** (sem backend próprio).

```
Aplicativo Android (Java + XML)
├── Camada UI         → Activities + Fragments
├── Lógica de Negócio → Services
├── Repositories      → Acesso ao Firebase
└── Models            → POJOs Java (mapeiam Firestore)
        ↓
Google Firebase
├── Firebase Auth     → Autenticação
├── Cloud Firestore   → Banco NoSQL em tempo real
└── FCM               → Notificações push
```

A documentação completa, com Diagrama de Casos de Uso, Diagrama de Classes, Modelo ER, Diagrama de Contexto, Containers e Componentes, está no relatório técnico do projeto.

---

## 🛠️ Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java |
| IDE | Android Studio |
| UI | XML (Android Layouts) |
| Banco de Dados | Firebase Firestore (NoSQL) |
| Autenticação | Firebase Authentication |
| Mensageria | Firebase Cloud Messaging (FCM) |
| Controle de versão | Git + GitHub |

---

## 🚀 Como rodar o projeto

### Pré-requisitos

- [Android Studio](https://developer.android.com/studio) (versão recente)
- JDK 17 ou superior
- Conta no [Firebase](https://console.firebase.google.com/)
- Dispositivo Android físico ou emulador (API 24+)

### Passo a passo

**1. Clonar o repositório**

```bash
git clone https://github.com/SEU_USUARIO/mindup.git
cd mindup
```

**2. Configurar o Firebase**

- Acesse o [Firebase Console](https://console.firebase.google.com/) e crie um novo projeto
- Adicione um app Android com o package `com.mindup` (ou o nome usado no projeto)
- Faça download do `google-services.json` e coloque na pasta `app/`
- No console, habilite:
  - **Authentication** → método **Email/Senha**
  - **Firestore Database** → modo de teste (por enquanto)
  - **Cloud Messaging**

**3. Abrir no Android Studio**

- File → Open → selecione a pasta do projeto
- Aguarde o Gradle sincronizar
- Conecte um dispositivo ou inicie um emulador
- Clique em **Run ▶️**

> ⚠️ **Importante:** o arquivo `google-services.json` **não está versionado** no repositório por questões de segurança. Cada desenvolvedor precisa gerar o seu próprio.

---

## 📂 Estrutura do projeto

```
app/src/main/java/com/mindup/
├── ui/             # Activities e Fragments
│   ├── LoginActivity
│   ├── RegisterActivity
│   ├── HomeActivity
│   ├── ChatActivity
│   ├── SOSActivity
│   └── AdminActivity
├── services/       # Lógica de negócio
│   ├── AuthService
│   ├── UserService
│   ├── MessageService
│   ├── SOSService
│   ├── NotificationService
│   └── AvailabilityService
├── repository/     # Acesso ao Firebase
│   ├── UserRepository
│   ├── MessageRepository
│   ├── SOSRepository
│   └── NotifRepository
└── model/          # POJOs Java
    ├── User
    ├── Student
    ├── Auxiliary
    ├── Coordinator
    ├── Conversation
    ├── Message
    ├── CallSOS
    ├── Availability
    └── HistoryMessages
```

---

## 👥 Perfis de usuário

| Perfil | Descrição |
|---|---|
| **Aluno** | Pode acionar o botão SOS, definir o nível de emergência, conversar com auxiliares disponíveis |
| **Auxiliar** | Psicólogos e orientadores. Define disponibilidade, recebe e responde solicitações SOS |
| **Coordenador** | Acesso administrativo: gerenciamento de usuários e monitoramento |

---

## 🗺️ Roadmap de desenvolvimento

- [x] Modelagem do sistema (UML, ER, Arquitetura)
- [ ] **Sprint 1:** Setup + Cadastro + Login (RF01, RF02)
- [ ] **Sprint 2:** Disponibilidade + Chat em tempo real (RF03, RF04, RF09, RF10)
- [ ] **Sprint 3:** Botão SOS + Notificações push (RF05, RF06, RF07, RF08)
- [ ] **Sprint 4:** Painel do Coordenador + polimento de UI
- [ ] **Sprint 5:** Testes finais e documentação

---

## 📝 Restrições conhecidas

- O sistema **não realiza rastreamento de localização preciso** do aluno dentro da escola, devido à baixa precisão do GPS em ambientes fechados
- Funciona **apenas em dispositivos Android**

---

## 👨‍💻 Autor

**Gustavo Novais de Oliveira**
Curso: Tecnologia em Desenvolvimento de Sistemas
Centro Universitário Católico Salesiano Auxilium — UniSALESIANO
Araçatuba/SP — 2026

**Orientador:** Prof. James
**Coorientadora:** Profa. Mirella

---

## 📄 Licença

Este projeto é de caráter acadêmico, desenvolvido como Trabalho de Conclusão de Curso (TCC). Uso e distribuição mediante consulta ao autor.

---

<div align="center">

*Pequenas vitórias: foque em resolver uma tarefa de cada vez.* 🌱

</div>
