<script>
    import markdownit from 'markdown-it'
    import { onMount } from 'svelte'
    const md = markdownit()
    let current_url = '.'
    var result = $state('')

    onMount(async () => {
        var file = await fetch(current_url + '/md/aapl.md')
        result = md.render(await file.text())    
    })
    </script>
    <article class="markdown-panel wide">
        {@html result}
    </article>
