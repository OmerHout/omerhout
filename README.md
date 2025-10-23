<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ÖMER HOUT | Kişisel Web Sayfası</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;700&family=Roboto:wght@300;400&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
    
    <style>
        :root {
            /* Sereniya Arka Planı */
            --background-color: #fcfbf5; 
            /* Sereniya Metin Rengi */
            --text-dark: #333333;
            /* Profil Kartı Rengi */
            --card-color: #6d5b5b; 
            /* Kart Metin Rengi */
            --text-light: #ffffff;
            /* Ana Başlık Fontu */
            --heading-font: 'Playfair Display', serif;
            /* Ana Başlık Büyüklüğü */
            --heading-size: 1.8em;
        }

        body {
            font-family: 'Roboto', sans-serif;
            background-color: var(--background-color);
            color: var(--text-dark);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        /* Navigasyon Çubuğu (Sereniya Stili) */
        .header-nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 50px;
            border-bottom: 1px solid rgba(51, 51, 51, 0.05);
        }

        .logo {
            font-family: var(--heading-font);
            font-size: 1.4em;
            font-weight: 500;
            color: var(--text-dark);
            text-decoration: none;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            font-size: 1.8em;
            margin-right: 8px;
            color: var(--text-dark);
        }

        .nav-links a {
            color: var(--text-dark);
            text-decoration: none;
            font-size: 1em;
            margin-left: 30px;
            opacity: 0.8;
            padding-bottom: 3px;
            transition: opacity 0.3s;
        }

        .nav-links a:hover {
            opacity: 1;
        }
        
        /* Ana İçerik Bölümü */
        .main-content {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: calc(100vh - 80px); /* Ekranın geri kalanını kapla */
            padding: 40px 20px;
        }
        
        /* Arka Plan Görseli ve Bulanıklığı */
        .background-image-card {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background-image: url('https://picsum.photos/1000/1500?random=1'); /* Geçici arka plan resmi */
            background-size: cover;
            background-position: center;
        }

        .background-image-card::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            backdrop-filter: blur(4px) brightness(0.7); 
            -webkit-backdrop-filter: blur(4px) brightness(0.7);
            z-index: -1; 
        }

        /* ************************************** */
        /* * PROFİL KARTI STİLİ (İKİNCİ ÖRNEK) * */
        /* ************************************** */
        .profile-card {
            background-color: var(--card-color);
            width: 90%;
            max-width: 350px;
            padding: 40px 20px 50px 20px; 
            border-radius: 5px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4); 
            position: relative;
            overflow: hidden;
        }
        
        /* Kartın kendi arka planı */
        .card-bg-overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: var(--card-color); 
            z-index: 1;
        }

        /* Kart içindeki tüm elemanları öne getir */
        .profile-card > * {
            position: relative;
            z-index: 2;
        }

        .profile-image-container {
            width: 130px;
            height: 130px;
            margin: 0 auto 25px auto;
            border-radius: 50%;
            overflow: hidden;
            border: 3px solid var(--text-light); 
            box-shadow: 0 0 0 5px rgba(255, 255, 255, 0.1);
        }

        /* Profil Resmi */
        .profile-image {
            width: 100%;
            height: 100%;
            object-fit: cover; /* Resmi daireye sığdırır */
            object-position: center top; /* Resmi daire içinde ortalar ve yukarı yaslar */
            display: block;
        }
        
        .name-title {
            color: var(--text-light);
            font-size: var(--heading-size);
            font-weight: 500;
            margin-bottom: 35px;
            margin-top: 5px;
        }

        .job-title, .bio-text {
            display: none; 
        }
        
        .social-icons {
            margin-top: 30px;
        }

        .social-icons a {
            color: var(--text-light);
            font-size: 1.7em;
            margin: 0 10px;
            transition: color 0.3s, transform 0.3s;
            text-decoration: none; 
        }

        .social-icons a:hover {
            color: #dcdcdc; 
            transform: scale(1.1);
        }

        .social-icons .x-icon:hover { color: #000000; }
        .social-icons .whatsapp-icon:hover { color: #25d366; }
        .social-icons .telegram-icon:hover { color: #0088cc; }


        /* Mobil Uyarlamalar */
        @media (max-width: 768px) {
            .header-nav {
                padding: 15px 20px;
            }
            .nav-links {
                display: none; 
            }
        }
    </style>
</head>
<body>

    <div class="header-nav">
        <a href="#" class="logo">
            <i class="fas fa-seedling"></i> ÖMER HOUT
        </a>
        <div class="nav-links">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </div>
    </div>

    <div class="main-content">
        
        <div class="profile-card">

            <div class="background-image-card"></div>
            
            <div class="profile-image-container">
                <img class="profile-image" src="omer_profil.jpg" alt="Profil Fotoğrafı">
            </div>

            <h1 class="name-title">ÖMER HOUT</h1>

            <h2 class="job-title"></h2> 
            <p class="bio-text"></p>

            <div class="social-icons">
                
                <a href="https://wa.me/905376848716" target="_blank" class="whatsapp-icon"><i class="fab fa-whatsapp"></i></a>
                
                <a href="https://t.me/omerhout" target="_blank" class="telegram-icon"><i class="fab fa-telegram-plane"></i></a>

                <a href="https://instagram.com/omer.a.h" target="_blank"><i class="fab fa-instagram"></i></a>
                
                <a href="https://facebook.com/" target="_blank"><i class="fab fa-facebook-f"></i></a>
                
                <a href="https://x.com/omer_a_h" target="_blank" class="x-icon">
                    <i class="fab fa-x-twitter"></i> 
                </a>
            </div>
            
        </div>
        
    </div>

</body>
</html>
