<img src="assets/logo_StudyHabit.png" width="480" alt="StudyHabit: Rotinas e Tarefas">

# StudyHabit

Aplicativo de celular para organizar a rotina de estudos em tarefas com prazo e categoria. Cada pessoa entra com a própria conta e vê só as próprias tarefas.

## O que o app faz

- Cria conta e faz login com e-mail e senha.
- Cria, edita e exclui tarefas.
- Mostra quantas tarefas foram concluídas e quantas restam.
- Atualiza a lista em tempo real quando os dados mudam.

## Feito com

- **React Native e Expo:** aplicativo
- **React Navigation:** navegação em pilha e em abas
- **Firebase Authentication:** contas e login
- **Cloud Firestore:** tarefas

## Como rodar

Você precisa do Node.js, de um projeto no [Firebase](https://console.firebase.google.com) e de um emulador ou celular.

1. Baixe o projeto e instale as dependências:

   ```bash
   git clone https://github.com/Renan-Dante/StudyHabit_App.git
   cd StudyHabit_App
   npm install
   ```

2. No Firebase, ative o login por e-mail e senha e crie um banco Firestore.
3. Troque os dados de [`src/config/firebase.js`](src/config/firebase.js) pelos do seu projeto.
4. Inicie com `npx expo start`.

Na primeira vez que a lista abrir, o Firestore pode pedir um índice para `userId` e `data_registro`. A mensagem de erro traz o link para criá-lo.

O projeto usa versões de 2023 do Expo e do React Native, e pode ser preciso atualizá-las para rodar em aparelhos atuais.

## Telas

O código de cada tela fica em [`src/screens`](src/screens):

| Pasta | Tela |
| --- | --- |
| `Login` | Entrada |
| `CreateUser` | Cadastro de usuário |
| `Home` | Lista de tarefas |
| `CreateActivitie` | Nova tarefa |
| `EditActivitie` | Edição de tarefa |
| `Account` | Conta e saída |

## Situação

Projeto de estudo. A marcação de tarefa concluída vale só enquanto o app está aberto: ela ainda não é salva no banco.
