# 👥 Sistema de Gestão de Visitantes e Membros

Um sistema web moderno, responsivo e integrado ao ecossistema Google, desenvolvido para facilitar o cadastro, controle e monitoramento de membros e visitantes em tempo real.

O projeto utiliza o **Google Apps Script** para servir uma interface customizada em HTML5/CSS3 conectada diretamente a uma base de dados no Google Planilhas.

## 🚀 Funcionalidades Principais

* **Menu Dinâmico de Gestão:** Painel central intuitivo para navegação rápida entre os módulos do sistema.
* **Módulo de Cadastro Completo:** Formulário inteligente para registrar Nome, WhatsApp, Categoria (Membro/Visitante) e observações detalhadas.
* **Resumo Geral Automatizado:** Consulta em tempo real na planilha para exibir o totalizador de pessoas cadastradas.
* **Emissão de Relatório Oficial:** Integração para compilar os dados e gerar um arquivo PDF automaticamente através do sistema.
* **Navegação Sudo-Safe:** Lógica JavaScript refinada utilizando `window.top.location` para contornar restrições de redirecionamento de iframes do Google.

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, CSS3 (Layout baseado em Flexbox/Grid, variáveis nativas e Tema Dark moderno) e JavaScript Assíncrono (ES6+).
* **Back-end & Integração:** Google Apps Script (`google.script.run`) atuando como ponte entre a interface e os serviços Google.
* **Banco de Dados:** Google Sheets (Planilhas Google) para armazenamento seguro e acessível dos registros.

## 📂 Estrutura do Código do Projeto

O sistema está estruturado em módulos limpos de visualização:
* `gestao.html` - Painel principal e hub de acessos do desenvolvedor.
* `registromembros.html` - Tela de formulário com tratamento de estados no botão (ex: bloqueio anti-duplo clique enquanto salva).
* `relatorio.html` - Painel de métricas e gatilho para download de arquivos.

## 📦 Como Clonar e Configurar o Projeto

Como este projeto roda acoplado ao Google Apps Script, para utilizá-lo ou fazer manutenções locais:

1. Clone este repositório em sua máquina:
   ```bash
   git clone [https://github.com/Kevintav2025/SistemaVisitanteMembros]
