# Manual do Desenvolvedor 

## Botão Flutuante do WhatsApp

**Configuração atual:**

```html
<a href="https://wa.me/5527999999999" 
   class="fixed bottom-4 right-4 bg-green-500 text-white p-3 rounded-full shadow-lg hover:bg-green-600 transition">
  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24">
    <path d="M..."/> <!-- Ícone do WhatsApp -->
  </svg>
</a>

## Galeria de Fotos

**Estrutura atual:**

html
<div class="grid grid-cols-2 md:grid-cols-3 gap-4">
  <img src="imagens/foto1.jpg" alt="Descrição da foto 1" class="object-cover rounded-lg shadow" />
  <img src="imagens/foto2.jpg" alt="Descrição da foto 2" class="object-cover rounded-lg shadow" />
  <!-- Outras fotos -->
</div>
Como adicionar uma nova foto:

html
<img src="imagens/nova-foto.jpg" alt="Descrição da nova foto" class="object-cover rounded-lg shadow" />
Salve a imagem na pasta imagens/.

* Inclua a nova linha dentro da <div> da galeria.

* Ajuste o atributo alt para acessibilidade.

* Teste em diferentes dispositivos para garantir responsividade.

## Estilos Oficiais

<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700&display=swap" rel="stylesheet">

/* Eu utilizei a Paleta oficial mesmo */
--cor-primaria: #FACC15;   /* Tailwind yellow-500 */
--cor-secundaria: #1F2937; /* Tailwind gray-900 */
--cor-texto-claro: #FFFFFF; /* Branco */
--cor-destaque: #F59E0B;   /* Tailwind yellow-600 */

