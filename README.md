# Master Seguros

Página da corretora Master Seguros para quem quer conhecer coberturas e reservar o cupom de inauguração.

🌐 **Site:** [https://masterseguros.vercel.app/](https://masterseguros.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/MasterSeguros](https://github.com/JorgeRamalho/MasterSeguros)

## Sobre

A Master Seguros apresenta seguros de auto, vida, residência, empresa, saúde e viagem em uma única página, com visual em azul-marinho e dourado. O visitante compara as categorias, lê diferenciais e depoimentos e se cadastra para o cupom de inauguração. O cadastro é validado no navegador e fica salvo apenas no próprio aparelho, sem envio a um servidor.

## Funcionalidades

- Vitrine dos seis produtos, com atalho de cotação para o cadastro: seguro auto, vida, residencial, empresarial, plano de saúde e seguro viagem.
- Carrossel de situações de proteção e sinistro, com reprodução automática, arraste, indicadores e barra de progresso.
- Menu com submenu de seguros, versão para celular e botão flutuante de WhatsApp.
- Painel principal com seletor rápido de cobertura e cartão que inclina ao passar o mouse.
- Formulário do cupom de inauguração (`MASTER40`), com validação de nome, data de nascimento, cidade, telefone, e-mail e endereço, máscara de telefone, contagem regressiva e cópia do código.
- Perguntas frequentes em sanfona, contadores animados, revelação ao rolar a página e barra de progresso da leitura.

## Tecnologias

- HTML
- CSS
- JavaScript puro
- Google Fonts (Playfair Display e Inter)

Não há `package.json`, React, TypeScript nem Node.js neste repositório.

## Como executar

O projeto é um site estático. Não há instalação de dependências.

```bash
git clone https://github.com/JorgeRamalho/MasterSeguros.git
cd MasterSeguros
```

Abra o arquivo `index.html` no navegador.

Para servir a pasta localmente:

```bash
python3 -m http.server 8000
```

O site abre em `http://localhost:8000`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página do site |
| `style.css` | Estilos, adaptação a telas diferentes e animações |
| `script.js` | Carrossel, menu, formulário e demais interações |
| `assets/` | Logo e imagem principal |
| `img/` | Fotos do carrossel |
| `CHANGELOG.md` | Histórico de evolução do projeto |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
