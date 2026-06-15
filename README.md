[kuzu.logo.png.html](https://github.com/user-attachments/files/28973664/kuzu.logo.png.html)
<img width="1024" height="1024" alt="kuzu-logo" src="https://github.com/user-attachments/assets/5995a0c5-d7f8-43cc-956c-cb8609261cfc" />[kuzu.logo.png.html](https://github.com/user-attachments/files/28973676/kuzu.logo.png.html)
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Token ve Logo Testi</title>
    <style>
        body { font-family: sans-serif; margin: 40px; }
        .logo-box { margin-top: 20px; min-height: 150px; }
        .logo-box img { max-width: 200px; display: none; }
        #özel-sözleşme { margin-top: 10px; padding: 5px; width: 350px; }
        select { padding: 5px; }
    </style>
</head>
<body>

    <h2>Sözleşme Seçimi</h2>
    
    <select id="sözleşme-seçim" onchange="checkCustomToken(this)">
        <option value="default">Bir Sözleşme Seçin</option>
        <option value="rasem_asm">RASEM ASM Sözleşmesi</option>
        <option value="özel">Özel Sözleşme Gir</option>
    </select>

    <input type="text" id="özel-sözleşme" placeholder="Sözleşme adresi buraya gelecek..." style="display:none;" />

    <div class="logo-box">
        </div>

    <script src="html.kuzu.lo.png.js"></script>

</body>
</html>
