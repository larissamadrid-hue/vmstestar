# Guia de Edição de Conteúdo — Emails, Journal e Notícias (News)

Este guia mostra exatamente onde cada conteúdo fica salvo no projeto e como editar ou adicionar novos itens.

---

## 1. Emails (`Mail`)

Os emails ficam em dois lugares:

### A) Emails iniciais (disponíveis desde o começo)
- **Arquivo:** `src/data/initialData.ts`
- **Constante:** `INITIAL_MAILS`

Para **editar** um email existente ou **adicionar** um novo na lista:
```ts
{
  id: 'e3', // ID único
  from: 'Nome do Remetente',
  email: 'remetente@dominio.com',
  subject: 'Assunto do email',
  preview: 'Texto curto exibido na prévia da caixa de entrada.',
  body: `Corpo completo do email.

Você pode quebrar linhas normalmente aqui dentro.`,
  time: '09:30',
  unread: true, // true = aparece como não lido; false = já lido
}
```

### B) Emails disparados por eventos/capítulos (ex.: Capítulo 4 e Capítulo 5)
- **Arquivo:** `src/App.tsx`
- **Constantes:**
  - `CH4_NEW_OFFICER_MAIL` e `CH4_NEW_OFFICER_MAIL_NOTIFICATION` (email da troca de comando no Cap. 4)
  - `CH5_INSPECTOR_WANGHO_MAIL` e `CH5_INSPECTOR_WANGHO_MAIL_NOTIFICATION` (email sobre Han Wangho no Cap. 5)

Para **editar** o texto desses emails, altere `subject`, `preview`, `body`, `from` ou `time` diretamente nessas constantes em `src/App.tsx`.

Para **disparar um novo email dinâmico** em um momento específico da história:
1. Crie a constante do email (`MailItem`) e da notificação (`PushNotification` com `app: 'mail'` e `targetApp: 'mail'`) no topo de `src/App.tsx`.
2. Quando o evento acontecer, adicione na lista de emails e notificações:
   ```ts
   setMails((prev) => [MEU_NOVO_EMAIL, ...prev]);
   setLockNotifications((prev) => [MINHA_NOTIF_EMAIL, ...prev]);
   setBannerNotifications((prev) => [MINHA_NOTIF_EMAIL, ...prev].slice(0, 2));
   ```

---

## 2. Journal (`Diário de Lee Sanghyeok`)

- **Arquivo:** `src/data/initialData.ts`

### A) Entradas fixas de cada capítulo
- **Constante:** `JOURNAL_BY_CHAPTER`
- Cada objeto define `chapter` (em qual capítulo aparece e nos seguintes) e `entry`:
```ts
{
  chapter: 3,
  entry: {
    id: 'j3',
    title: 'Day 03 — Título da entrada',
    body: 'Texto completo da entrada do diário...',
    date: 'Saturday, Oct 24',
    mood: 'Tense', // ex.: 'Focused', 'Alert', 'Tense', 'Urgent', 'Cautious'
  },
}
```
> **Observação:** `JOURNAL_BY_CHAPTER` fica em ordem decrescente (do capítulo mais novo para o mais antigo) para que a entrada mais recente apareça no topo do app.

### B) Cena automática de escrita do Journal (ex.: abertura do Capítulo 5)
- **Constante:** `CH5_JOURNAL_SCRIPT` (em `src/data/initialData.ts`)
```ts
export const CH5_JOURNAL_SCRIPT: JournalScriptedIntro = {
  id: 'j5',
  title: 'Day 05 — Weighing the Offer',
  mood: 'Cautious',
  date: 'Sunday, Oct 25',
  prefilledText: 'Metade do texto que já aparece escrita quando a tela abre... ',
  typedText: 'Segunda metade que o Sanghyeok digita ao vivo na tela.',
};
```
- **Bloqueio de edição (`readOnly`):** em `src/App.tsx`, dentro de `<JournalApp readOnly={selectedChapter === 5} ... />`. Se quiser bloquear ou liberar a escrita manual em outros capítulos, basta ajustar essa condição.

---

## 3. News (`Notícias` no Google / Safari)

### A) Texto e seções das notícias
- **Arquivo:** `src/data/initialData.ts`
- **Constante:** `NEWS_ARTICLES`

Cada notícia tem este formato:
```ts
{
  id: 'minha-nova-noticia', // ID único usado nas abas e notificações
  source: 'gyeonggwan-herald.kr · Breaking Crime',
  headline: 'MANCHETE PRINCIPAL EM DESTAQUE',
  byline: 'By Kim K. · Gyeong-gwan Crime Desk',
  sections: [
    {
      heading: '', // vazio para os primeiros parágrafos, ou um subtítulo em maiúsculas
      paragraphs: [
        'Primeiro parágrafo da matéria...',
        'Segundo parágrafo da matéria...',
      ],
    },
    {
      heading: 'SUBTÍTULO DA SEGUNDA SEÇÃO',
      paragraphs: [
        'Parágrafos da segunda seção...',
      ],
    },
  ],
}
```

### B) Nome da aba e liberação por capítulo
1. **Título da aba no navegador:** em `src/App.tsx`, atualize a função `getArticleTabTitle(articleId)` para retornar o título curto da sua nova notícia.
2. **Filtro de desbloqueio:** em `src/components/apps/SocialAndDockApps.tsx` (dentro de `SafariApp`), adicione uma prop/regra em `availableArticles`:
   ```ts
   if (a.id === 'minha-nova-noticia') return unlockedMinhaNoticia;
   ```
   E em `src/App.tsx`, passe `postedNewsIds.includes('minha-nova-noticia')` para o `<SafariApp />` e inclua `'minha-nova-noticia'` em `setPostedNewsIds([...])` no capítulo ou gatilho desejado.
3. **Popup / Notificação de Breaking News:**
   - Para disparar **alerta de emergência + notificação**, basta adicionar o `id` da notícia em `postedNewsIds`.
   - Para abrir um **popup na tela** (como os dos Capítulos 3 e 4), crie um estado e modal seguindo o mesmo padrão de `ch3NewsPopupOpen` / `ch4NewsPopupOpen` em `src/App.tsx`.
   - Se quiser que algo aconteça quando o jogador **scrollar a notícia até o final**, adicione o `id` da notícia dentro da função `handleReachArticleBottom(articleId)` em `src/App.tsx`.
