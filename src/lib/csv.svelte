<script>
import markdownit from 'markdown-it'
import { onMount } from 'svelte'
const md = markdownit()
let current_url = '.'
var result = $state('')

onMount(async () => {
    console.log(current_url + '/md/_cv.md')
    var file = await fetch(current_url + '/md/aacv.md')
    result = md.render(await file.text())    
})
</script>
<article class="markdown-panel wide">
    {@html result}
</article>

