[EM BREVE]

🐛 Correções de Bugs (Issues do GitHub) Fix #12: Implementar @media (max-width: 768px) para transformar o menu em hambúrguer.

Fix #11: Remover a string "Em breve" e injetar os cards de serviços reais.

Fix #10: Adicionar o EventListener no formulário para capturar o submit.

Fix #9: Substituir o ano estático no rodapé por document.write(new Date().getFullYear()).

Fix #8 & #7: Localizar e substituir o telefone (0000-0000) e o e-mail .rb pelos dados oficiais.

Fix #5 & #4: Ajustar o background-color e color para garantir o ratio de contraste 4.5:1 (Ferramenta: Lighthouse/Axe).

Fix #3: Validar os caminhos de imagem: de src="logo.png" para src="assets/img/logo.png".

Fix #2 & #1: Revisão textual e alteração da tag <title> no HTML.

🚀 Novas Funcionalidades (Features) WhatsApp Direct:

Link: [https://wa.me/55[DDD][NUMERO]](https://wa.me/55%5BDDD%5D%5BNUMERO%5D)

Ação: Criar um botão flutuante (position: fixed) no canto inferior direito.

Galeria de Fotos:

Ação: Configurar container com display: grid e grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)).

Manutenção: Para adicionar novas fotos, basta inserir a tag  dentro do container da galeria.

🎨 Identidade Visual (Style Guide) Para manter o padrão durante a codificação, utilize estas variáveis:

Cores:

--primary: Definir tom de destaque (ex: Azul #007BFF).

--text: Definir cinza escuro para leitura (ex: #333333).

Fontes:

font-family: 'Montserrat', sans-serif; (Para títulos).

font-family: 'Open Sans', sans-serif; (Para textos longos).
