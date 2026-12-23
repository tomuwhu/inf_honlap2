<script>
    var current_url = '.'
</script>
<div class="c">
    <div class="image"><img src="{current_url}/myface.jpg" alt="MyFace"></div>
    <div class="elerh">
        <h2>Dr. Németh Tamás</h2>
        <p><a href="https://inf.u-szeged.hu/" target="_blank">SZTE TTIK Informatikai Intézet</a></p>
        <p>Oktatási intézetvezető-helyettes</p>
        <p><a href="https://inf.u-szeged.hu/fcs" target="_blank">Számítástudomány Alapjai Tanszék</a></p>
        <p>Egyetemi adjunktus</p>
        <p>Szeged, Tisza Lajos krt. 103. (Irinyi Épület, 66-os szoba)</p>
        <div class="contact">
        <p class="email">t n e m e t h  @   i n f . u - s z e g e d . h u</p>
        <span>külső vonal: (62) 343-435</span> / <span>belső vonal: 3435</span>
        </div>
    </div>
</div>
<style>
    .email {
        letter-spacing: -2px;
        user-select: none;
    }
    .c {
        display: flex; flex-wrap: wrap; gap: 16px; max-width: 1100px; margin: auto; align-items: flex-start;
    }
    .elerh {
        text-align: left;
        flex: 1 1 260px; min-width: 0; overflow-wrap: anywhere; font-size: 18px;
    }
    .image {
        margin: 0;
    }
    .image img {
        width: 150px; max-width: 100%; height: auto;
        border-radius: 20px;
        border: solid 10px white;
    }
    h2 {
        padding-top: 10px;
    }
    p {
        padding: 0px;
        margin: 0px;
        margin-top: 5px;
    }
    a {
        color: blanchedalmond;
    }
    a:visited {
        color: rgb(201, 183, 156);
    }
    a:hover {
        color: #535bf2;
    }

    @media (max-width: 650px) {
        .c { flex-direction: column; align-items: center; }
        .elerh { flex: 1 1 auto; width: 100%; text-align: center; font-size: 16px; }
        .email { letter-spacing: 0; }
        .image img { width: 120px; }
    }
</style>
