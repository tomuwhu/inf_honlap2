<script>
    import markdownit from 'markdown-it'
    const md = markdownit()
    var selected_subject = $state(0)
    var selected_year = $state(0)
    var result = $state('')
    let content = $state()
    let copyStatus = $state('')
    let requestId = 0
    let copyTimer
    const list = $state([
        {name: 'Algoritmusok és adatszerkezetek I.', years: [2024, '2009-2014'], mds: ['alga1', 'alga1_old']},
        {name: 'Algoritmizálás', years: ['2012-jelenleg'], mds: ['algo']},
        {name: 'Elemi informatika I.', years: ['2016-2020'], mds: ['eli1']},
        {name: 'Elemi informatika II.', years: ['2016-2020'], mds: ['eli2']},
        {name: 'Informatikai alkalmazások', years: ['2016-2022'], mds: ['infalk']},
        {name: 'Oktatást támogató informatikai rendszerek', years: ['2016-jelenleg'], mds: ['otir']},
        {name: 'Programozási versenyek feladatainak megoldása', years: ['2016-2024'], mds: ['pmsz']},
        {name: 'Dokumentumkészítés és publikálás', years: ['2026-jelenleg'], mds: ['dokkp']},
        {name: 'Számítógépes rendszerek', years: ['2025-jelenleg'], mds: ['szgr']},
        {name: 'Algoritmusok és adatszerkezetek II / Fejlett algoritmusok és adatszerkezetek', years: ['2026-jelenleg'], mds: ['fejlalg']},
        //{name: 'Webes technológiák - SvelteKit/Drizzle/Turso/Lucia', years: ['2024'], mds: ['wt']},
        //{name: 'Elemi algoritmusok és adatstruktúrák alkalmazása a szoftverfejlesztésben', years: ['tervezett: 2025 ősz'], mds: ['dsinszofteng']},
        //{name: 'Elemi algoritmusok és programozási eszközök a közoktatásban', years: ['Új tanárképzős tárgy'], mds: ['algandprogakn']},
        //{name: 'Brython', years: ['Új tanárképzős tárgy'], mds: ['brython']},
    ])
    var ssyears = $derived(list[selected_subject - 1]?.years ?? [])
    let current_url = '.'
    const getmd = async () => {
        const id = ++requestId
        result = ''
        copyStatus = ''
        const filename = list[selected_subject - 1]?.mds[selected_year]
        if (!filename) return
        try {
            const file = await fetch(current_url + '/md/' + filename + '.md')
            if (!file.ok) throw new Error('Betöltési hiba')
            const markdown = await file.text()
            if (id === requestId) result = md.render(markdown)
        } catch {
            if (id === requestId) result = '<p>A tárgyleírás nem tölthető be.</p>'
        }
    }

    async function copyContent() {
        if (!content) return
        clearTimeout(copyTimer)
        const id = requestId
        const plain = content.innerText
        try {
            if (navigator.clipboard?.write && typeof ClipboardItem !== 'undefined') {
                try {
                    await navigator.clipboard.write([new ClipboardItem({
                        'text/plain': new Blob([plain], { type: 'text/plain' }),
                        'text/html': new Blob([content.innerHTML], { type: 'text/html' })
                    })])
                } catch {
                    await navigator.clipboard.writeText(plain)
                }
            } else if (navigator.clipboard?.writeText) {
                await navigator.clipboard.writeText(plain)
            } else {
                const area = document.createElement('textarea')
                const focused = document.activeElement
                area.value = plain
                area.style.position = 'fixed'
                area.style.opacity = '0'
                document.body.append(area)
                try {
                    area.select()
                    if (!document.execCommand('copy')) throw new Error('Másolási hiba')
                } finally {
                    area.remove()
                    focused?.focus()
                }
            }
            if (id === requestId) {
                copyStatus = 'Másolva!'
                copyTimer = setTimeout(() => { if (id === requestId) copyStatus = '' }, 1800)
            }
        } catch {
            if (id === requestId) copyStatus = 'A másolás nem sikerült.'
        }
    }
</script>
{#if selected_subject > 0}
<div class="subject-controls">
    <div class="selectrow">
        <select class="ui fluid dropdown" bind:value={selected_subject} aria-label="Tantárgy"
            onchange={() => {
                selected_year = 0
                getmd()
            }}>
            {#each list as item, index}
                <option value={index+1}>{item.name}</option>
            {/each}
        </select>
    </div>
    <div class="selectrow2">
        <select class="ui fluid dropdown" bind:value={selected_year} onchange={getmd} aria-label="Tanév">
            {#each ssyears as year, key}
                <option value={key}>{year}</option>
            {/each}
        </select>
    </div>
    <button onclick={() => {
        requestId++
        selected_year = 0
        selected_subject = 0
    }} class="ui small blue button">Vissza</button>
</div>
<div class="ui divider"></div>
<section class="markdown-panel">
    <div class="copy-toolbar">
        <span class="copy-status" role="status">{copyStatus}</span>
        <button type="button" class="copy-icon" class:copied={copyStatus === 'Másolva!'} onclick={copyContent} disabled={!result} aria-label="Tárgyleírás másolása" title={copyStatus || 'Másolás'}>
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                {#if copyStatus === 'Másolva!'}
                    <path d="m5 12 4 4L19 6" />
                {:else}
                    <rect x="8" y="8" width="12" height="12" rx="2" />
                    <path d="M16 8V6a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h2" />
                {/if}
            </svg>
        </button>
    </div>
    <article bind:this={content}>
        {@html result}
    </article>
</section>
{:else}
<div>
    <h2>Oktatott tárgyak</h2>
    <div class="table-scroll">
        <table class="ui table x">
        <thead>
            <tr>
                <th>Neve</th>
                <th>Szemeszter</th>
            </tr>
        </thead>
        <tbody>
        {#each list as item, index}
            <tr><td>{item.name}</td><td>
                {#each item.years as year}
                    <button class="ui blue small button year"
                    onclick={() => {
                        selected_subject = index + 1
                        selected_year = item.years.indexOf(year)
                        getmd()
                    }}>{year}</button>
                {/each}
            </td></tr>
        {/each}
        <tr><td></td><td></td></tr>
        </tbody>
        </table>
    </div>
</div>
{/if}
<style>
    table.x {
        border-collapse: collapse;
        width: 100%;
        max-width: 800px;
        margin: auto;
        text-align: center;
        table-layout: auto;
    }
    .table-scroll { width: 100%; overflow-x: auto; }
    td { overflow-wrap: anywhere; }
    button.year { padding: 8px; margin: 3px; white-space: normal; }
    .subject-controls {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: 8px;
        max-width: 960px;
        margin: 0 auto;
    }
    .selectrow { flex: 1 1 320px; min-width: 0; }
    .selectrow2 { flex: 0 1 220px; min-width: 0; }
    select { width: 100%; max-width: 100%; min-width: 0; }
    .markdown-panel { position: relative; }
    .copy-toolbar { position: absolute; top: 6px; right: 6px; z-index: 1; }
    .copy-icon {
        display: grid;
        place-items: center;
        width: 36px;
        height: 36px;
        padding: 0;
        border: 1px solid transparent;
        border-radius: 6px;
        background: transparent;
        color: #b4cbe0;
        cursor: pointer;
    }
    .copy-icon:hover, .copy-icon:focus-visible { background: #333; border-color: #687a8b; }
    .copy-icon.copied { color: #9ee6ad; }
    .copy-icon:disabled { opacity: .4; cursor: default; }
    .copy-status {
        position: absolute;
        width: 1px;
        height: 1px;
        padding: 0;
        overflow: hidden;
        clip-path: inset(50%);
        white-space: nowrap;
    }
    article > :global(:first-child) { padding-inline: 34px; }
    @media (max-width: 650px) {
        .selectrow { flex-basis: 100%; }
        .selectrow2 { flex: 1 1 0; }
        table.x { display: table; }
        table.x :global(thead) { display: table-header-group; }
        table.x :global(tbody) { display: table-row-group; }
        table.x :global(tr) { display: table-row; }
        table.x :global(th), table.x :global(td) {
            display: table-cell !important;
            padding: 8px !important;
        }
        table.x :global(td:first-child) { width: 65%; }
    }
</style>