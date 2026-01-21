# Agenda AH (PWA) — Premium Offline

Uma agenda offline-first focada em **continuidade** e **clareza mental**:

- Calendário mensal com marcadores (Âncora/Complementos/Notas/Arquivos)
- Registro diário (Âncora do dia + Complementos + Notas + Tags)
- Anexos (fotos e documentos) salvos **offline** no aparelho (IndexedDB)
- Livro-caixa por dia
- Exportação de **PDF premium** (imprimir → salvar como PDF), com:
  - capa + KPIs
  - borda em todas as páginas
  - títulos coloridos
  - miniaturas de imagens (opcional)
  - livro-caixa (opcional)
- Backup e Importação (JSON)

## Rodar no computador (rápido)
1. Extraia o ZIP.
2. Abra a pasta no **VS Code**.
3. Instale/ative **Live Server**.
4. Clique com o direito em `index.html` → **Open with Live Server**.

> Abrir com duplo clique (file://) pode funcionar, mas o PWA/Service Worker fica limitado.

## Instalar no celular
- Hospede no **GitHub Pages** (ou qualquer hospedagem estática).
- Abra no Chrome/Edge do celular.
- Menu → **Instalar app** / **Adicionar à tela inicial**.

## Backup
Use o botão **Backup** para baixar um `.json` com tudo.
Depois, use **Importar** para restaurar.

## Estrutura
- index.html
- styles.css
- app.js
- sw.js
- manifest.webmanifest
- offline.html
- icons/
- favicon.ico
