# websitem
http://localhost:8158/index.html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Osmanlı Kuruluş Dönemi</title>
    <style>
        body {
            background-color: #fdf6e3;
            color: #2c3e50;
            font-family: 'Segoe UI', Tahoma, sans-serif;
            margin: 0;
            padding: 20px;
        }
        header {
            text-align: center;
            padding: 20px;
            background-color: #8b4513;
            color: white;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        .container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }
        .card {
            background: white;
            border-left: 5px solid #d4af37;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        .card h2 {
            margin-top: 0;
            color: #8b4513;
            font-size: 1.4em;
        }
        .info {
            font-size: 0.95em;
            line-height: 1.6;
        }
        .date-box {
            background: #eee;
            padding: 5px 10px;
            border-radius: 5px;
            display: inline-block;
            margin-bottom: 10px;
            font-weight: bold;
            font-size: 0.85em;
        }
        .desc {
            color: #555;
            border-top: 1px solid #eee;
            padding-top: 10px;
            margin-top: 10px;
        }
    </style>
</head>
<body>

    <header>
        <h1>Osmanlı Kuruluş Dönemi Padişahları</h1>
        <p>Devlet-i Aliyye'nin Temellerini Atan Sultanlar</p>
    </header>

    <div class="container">
        
        <div class="card">
            <h2>Osman Gazi</h2>
            <div class="date-box">Doğum: 1258 | Ölüm: 1326</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1299 - 1326</p>
                <p class="desc">Osmanlı Devleti'nin kurucusudur. İlk Osmanlı parasını bastırmış ve aşiretten devlete geçişin temelini atmıştır.</p>
            </div>
        </div>

        <div class="card">
            <h2>Orhan Gazi</h2>
            <div class="date-box">Doğum: 1281 | Ölüm: 1362</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1326 - 1359</p>
                <p class="desc">Bursa'yı fethedip başkent yapmıştır. İlk düzenli orduyu (Yaya ve Müsellem) kurmuştur.</p>
            </div>
        </div>

        <div class="card">
            <h2>I. Murad (Hüdavendigar)</h2>
            <div class="date-box">Doğum: 1326 | Ölüm: 1389</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1359 - 1389</p>
                <p class="desc">"Sultan" unvanını kullanan ilk padişahtır. I. Kosova Savaşı sonunda meydanda şehit edilmiştir.</p>
            </div>
        </div>

        <div class="card">
            <h2>I. Bayezid (Yıldırım)</h2>
            <div class="date-box">Doğum: 1360 | Ölüm: 1403</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1389 - 1402</p>
                <p class="desc">İstanbul'u ilk kez kuşatan padişahtır. Niğbolu Zaferi ile "Sultan-ı İklim-i Rum" unvanını almıştır.</p>
            </div>
        </div>

        <div class="card">
            <h2>I. Mehmed (Çelebi)</h2>
            <div class="date-box">Doğum: 1389 | Ölüm: 1421</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1413 - 1421</p>
                <p class="desc">Fetret Devri'ne son verdiği için devletin ikinci kurucusu kabul edilir.</p>
            </div>
        </div>

        <div class="card">
            <h2>II. Murad</h2>
            <div class="date-box">Doğum: 1404 | Ölüm: 1451</div>
            <div class="info">
                <p><strong>Hüküm:</strong> 1421 - 1451</p>
                <p class="desc">Fatih Sultan Mehmet'in babasıdır. Varna ve II. Kosova savaşlarıyla Haçlıları bozguna uğratmıştır.</p>
            </div>
        </div>

    </div>

</body>
</html>
