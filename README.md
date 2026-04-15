# Desafio Técnico - Full Stack Developer (Pleno/Sênior)

Olá! Ficamos muito felizes com o seu interesse em fazer parte do nosso time. 

Este repositório contém o desafio técnico para a vaga de Desenvolvedor Full Stack Pleno/Senior. Nosso objetivo aqui não é apenas ver se você consegue entregar as funcionalidades, mas entender **como você pensa, como estrutura seu código e como toma decisões de arquitetura**.

## 🎯 O Desafio: MVP de Sistema de Agendamentos

Nossa empresa possui diversos projetos, incluindo um sistema de agendamento para salões de beleza. Seu desafio é construir um **MVP (Produto Mínimo Viável) de um Sistema de Agendamentos**. 

Para deixar o desafio mais dinâmico, **o ramo de atuação é livre**. Você pode construir um agendador para salões de beleza, quadras de esporte, estúdios de tatuagem, clínicas, etc. Fica a seu critério!

### 💻 Stack Tecnológica

**A escolha da tecnologia é totalmente livre!** Sinta-se à vontade para usar Java, Python, Ruby, Go, C# ou qualquer ecossistema no qual você seja mais produtivo e consiga demonstrar sua senioridade.

**Porém, temos um detalhe:** nós ficaríamos *muito animados* se você decidisse estruturar o projeto utilizando a stack que utilizamos no nosso dia a dia por aqui:
* **Backend:** Node.js (18+), Express, Sequelize (ORM) e PostgreSQL.
* **Frontend:** React.js com Next.js.

## 📋 Requisitos e Perfis de Acesso

O sistema deve prever 3 perfis de usuários distintos:

### 1. Cliente Final
O foco aqui é conversão. O cadastro deve ter o mínimo de atrito possível (peça apenas os dados essenciais).
* Deve poder se cadastrar e fazer login facilmente.
* Deve poder buscar/visualizar agendas abertas dos negócios.
* Deve poder solicitar um agendamento.
* Deve poder visualizar o status dos seus pedidos de agendamento.

### 2. Dona(o) do Negócio
A visão de quem gerencia o estabelecimento.
* Deve visualizar solicitações de agendamento pendentes para aprovação.
* Deve poder abrir sua agenda (disponibilizar dias e horários para os clientes).
* Deve visualizar os atendimentos do dia e os cancelados.
* **Plus (Opcional):** Visualização de possíveis choques de horário antes de aprovar.
* *Sugestão de UI/UX:* Uma interface em formato de calendário mostrando horas disponíveis vs. horas ocupadas na agenda.

### 3. Administrador (Admin)
O gestor global da plataforma.
* Controle total (C.R.U.D. organizado) de todos os Donos de Negócios.
* Gestão de clientes cadastrados.
* Visão geral de agendamentos e seus status.

## ⚙️ Regras de Negócio e Status

* **Prevenção de Choque de Horários (Obrigatório):** O sistema não deve permitir que dois clientes reservem exatamente o mesmo horário com o mesmo profissional/negócio. Você pode planejar a reserva do horário/dia no momento da solicitação temporariamente até sua conclusão, similar a plataforma do ingresso.com por exemplo, ou utilizar outra abordagem que julgue melhor.
* **Status Sugeridos para Agendamentos:** `"Em análise"`, `"Confirmado"`, `"Cancelado"` e `"Concluído"`. Sinta-se livre para adicionar novos status se achar necessário para o fluxo.

## 🚫 O que NÃO é esperado (Fora de Escopo)
Não perca tempo implementando:
* Controle de estoque de produtos.
* Módulo de CRM complexo ou histórico financeiro.
*(A menos que você queira adicionar como um diferencial, mas foque primeiro nos requisitos principais).*

## 🏗️ Estrutura e Entrega

* **Repositório:** Por conveniência, pode ser um *monorepo* (pastas `backend` e `frontend` separadas no mesmo repositório).
* **Disponibilidade:** Fique à vontade para fazer o deploy em clouds com planos starter gratuito ou de baixo custo (Railway, Render, AWS, etc.) **OU** fornecer instruções diretas para rodar o projeto localmente.
* **Documentação:** O seu repositório DEVE conter um `README.md` seu explicando:
    1.  Instruções claras e passo a passo de como rodar o projeto (Docker é muito bem-vindo).
    2.  Se possível, apresentação sucinta da regra de negócio e do ramo escolhido por você.
    3.  Se possível, Diagrama Entidade-Relacionamento (ERD) pra entendermos a estrutura do banco escolhida por você.                                                                                        

## 🚀 Como Entregar

Para garantir a privacidade do seu teste e evitar que outros candidatos vejam sua solução, por favor **NÃO** faça um Fork público deste repositório e **NÃO** abra um Pull Request para cá.

Siga os passos abaixo:

1. Crie um **repositório privado** no seu GitHub pessoal e faça o push do seu código para lá.
2. Adicione os usuários **FredoGlossExpress**, **antoninojunior** e **FelipeFerreiraGloss** e como colaboradores do seu repositório para que um de nós possa avaliar o seu código.
3. Envie um e-mail para **matheus.fredo@glossexpress.com**, **antonino.junior@glossexpress.com** e **felipe.ferreira@glossexpress.com**, contendo o link do seu repositório. 
   * *Opcional:* Sinta-se à vontade para nos avisar também pelo WhatsApp por onde conversamos inicialmente com você!

---
Boa sorte!
