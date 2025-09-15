# crudramificadoLiftRank - Sistema de Powerlifting com Conquistas
📋 Sobre o Sistema
LiftRank é um sistema completo de gerenciamento de treinos de powerlifting que funciona diretamente no navegador, utilizando um banco de dados SQLite integrado. A aplicação permite que usuários registrem seus treinos, acompanhem seu progresso, ganhem pontos e conquistem badges por seus achievements.

🚀 Funcionalidades Principais
Sistema de Autenticação: Login com email e senha

Registro de Treinos: Adição de exercícios (Supino, Agachamento e Levantamento Terra)

Cálculo de Pontos: Sistema automático baseado em peso, repetições e séries

Acompanhamento de Progresso: Barras visuais mostrando evolução em cada exercício

Sistema de Conquistas: Badges por marcas alcançadas e consistência

Ranking de Usuários: Comparação de desempenho entre usuários

Histórico Completo: Visualização e edição de todos os treinos registrados

Importação/Exportação: Backup e restauração dos dados

🏆 Sistema de Conquistas (Badges)
Badges por Exercício
Cada exercício possui 5 níveis de badges baseados no peso máximo alcançado:

Supino
Bronze: 100kg

Prata: 150kg

Ouro: 200kg

Platina: 250kg

Lenda: 300kg

Agachamento
Bronze: 150kg

Prata: 200kg

Ouro: 300kg

Platina: 350kg

Lenda: 400kg

Levantamento Terra
Bronze: 200kg

Prata: 250kg

Ouro: 350kg

Platina: 400kg

Lenda: 500kg

Badges Gerais
Primeiro Treino: Completou o primeiro treino registrado

Consistência: Completou 10 treinos no total

Dedicado: Completou 30 treinos no total

🎯 Sistema de Pontuação
Os pontos são calculados automaticamente com a fórmula:

text
Pontos = Peso × Repetições × Séries × Fator do Exercício
Onde os fatores são:

Supino: 1.2

Agachamento: 1.5

Levantamento Terra: 1.8

💾 Banco de Dados
O sistema utiliza SQL.js para criar e gerenciar um banco de dados SQLite completo que é armazenado no localStorage do navegador. As tabelas incluem:

usuarios: Informações dos usuários e pontuação

exercicios: Dados dos exercícios disponíveis

treinos: Registro de todos os treinos realizados

badges: Definições das conquistas

usuario_badges: Relação de conquistas obtidas por cada usuário

🔧 Como Usar
Acesse a aplicação no navegador

Faça login com um dos usuários de teste:

Email: usuario@email.com | Senha: 123

Email: carlos@email.com | Senha: 123

Email: ana@email.com | Senha: 123

Na aba "Exercícios", clique em "Novo Exercício" para registrar um treino

Acompanhe seu progresso nas barras de cada exercício

Verifique suas conquistas na aba "Conquistas"

Compare seu desempenho com outros usuários na aba "Ranking"

📊 Gestão de Dados
Carregar Banco: Importe um arquivo .db existente

Exportar Banco: Faça backup dos seus dados

Resetar Banco: Reinicie completamente o sistema (perde todos os dados)

🛠️ Tecnologias Utilizadas
HTML5, CSS3 e JavaScript puro

SQL.js (SQLite compilado para WebAssembly)

Font Awesome para ícones

LocalStorage para persistência de dados

Este sistema é ideal para praticantes de powerlifting que desejam acompanhar seu progresso de forma gamificada, com metas claras e reconhecimento por conquistas.

