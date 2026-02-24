<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Leilão Guimarães | Catálogo Premium</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            background: linear-gradient(to bottom, #3f3f3f, #525252);
            color: #fff;
            font-family: 'Segoe UI', Roboto, sans-serif;
            min-height: 100vh;
        }

        header {
            background: linear-gradient(to bottom, #111, #27272a);
            padding: 30px 20px;
            text-align: center;
            border-bottom: 2px solid #dc2626;
        }

        header h1 {
            font-size: 2.2rem;
            text-transform: uppercase;
            letter-spacing: 3px;
        }

        header h1 span { color: #dc2626; }
        header p { color: #d4d4d8; margin-top: 10px; font-size: 1.1rem; }

        .container {
            max-width: 1280px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
            gap: 24px;
        }

        .card {
            background: #000;
            border-radius: 16px;
            overflow: hidden;
            border: 1px solid #27272a;
            transition: all 0.3s ease;
        }

        .card:hover {
            transform: translateY(-10px);
            border-color: #dc2626;
            box-shadow: 0 0 30px rgba(220, 38, 38, 0.3);
        }

        .card:hover .card-img { transform: scale(1.1); }

        .img-box {
            width: 100%;
            height: 190px;
            overflow: hidden;
        }

        .card-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .content { padding: 18px; }

        .marca-tag {
            font-size: 11px;
            color: #ef4444;
            text-transform: uppercase;
            font-weight: bold;
            letter-spacing: 2px;
        }

        .modelo {
            font-size: 1.1rem;
            font-weight: 600;
            color: #fff;
            margin: 6px 0 16px;
        }

        .preco-box {
            background: #f4f4f5;
            padding: 10px 12px;
            border-radius: 8px;
            margin-bottom: 14px;
        }

        .preco-label {
            font-size: 11px;
            color: #52525b;
            display: block;
            margin-bottom: 2px;
        }

        .preco-valor {
            font-size: 1.3rem;
            font-weight: bold;
            color: #18181b;
        }

        .btn-lance {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            width: 100%;
            background: #16a34a;
            color: #fff;
            font-weight: bold;
            padding: 12px;
            border-radius: 8px;
            border: none;
            cursor: pointer;
            font-size: 0.95rem;
            transition: background 0.3s;
            text-decoration: none;
        }

        .btn-lance:hover { background: #15803d; }

        .btn-lance svg { width: 20px; height: 20px; flex-shrink: 0; }

        footer {
            text-align: center;
            padding: 40px;
            color: #71717a;
            border-top: 1px solid #27272a;
            margin-top: 20px;
        }

        /* Botão flutuante WhatsApp */
        .whatsapp-float {
            position: fixed;
            bottom: 24px;
            right: 24px;
            background: #22c55e;
            color: #fff;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 20px rgba(0,0,0,0.4);
            transition: all 0.3s;
            z-index: 999;
            text-decoration: none;
        }

        .whatsapp-float:hover {
            background: #16a34a;
            transform: scale(1.1);
        }

        .whatsapp-float svg { width: 30px; height: 30px; }

        @media (max-width: 600px) {
            header h1 { font-size: 1.6rem; }
            .grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

<header>
    <h1><span>LEILÃO</span> GUIMARÃES</h1>
    <p>Sua oportunidade de garantir seu veículo novo chegou!!</p>
</header>

<div class="container">
    <div class="grid" id="catalogo"></div>
</div>

<footer>&copy; Desde 2014 Leilão Guimarães - Sistema de Leilões de Veículos no Brasil</footer>

<!-- Botão flutuante -->
<a class="whatsapp-float" id="whatsapp-float" href__="#" target="_blank">
    <svg fill="currentColor" viewBox="0 0 24 24">
        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
    </svg>
</a>

<script>
    // ⚠️ COLOQUE SEU NÚMERO AQUI (código do país + DDD + número, sem espaços)
    const WHATSAPP_NUMBER = "55719";

    const carros = [
        { marca: 'Ford', modelo: 'Ford Ranger Limited 2024', preco: 'R$ 43.900', img: 'https://www.autoo.com.br/fotos/2024/2/960_720/rangerlimitedabre5_15022024_77491_960_720.jpg' },
        { marca: 'Jeep', modelo: 'Jeep Compass S', preco: 'R$ 36.200', img: 'https://i0.statig.com.br/bancodeimagens/imgalta/3c/ls/84/3cls84w5ewl2me4d28ygmuox3.jpg' },
        { marca: 'Hyundai', modelo: 'Hyundai Creta Ultimate', preco: 'R$ 32.500', img: 'https://revistacarro.com.br/wp-content/uploads/2024/12/Hyundai-980x735.jpg' },
        { marca: 'Renault', modelo: 'Renault Duster Iconic', preco: 'R$ 14.000', img: 'https://s3.ecompletocarros.dev/images/lojas/222/veiculos/68388/veiculoInfoVeiculoImagesMobile/vehicle_image_1627445132_d41d8cd98f00b204e9800998ecf8427e.jpeg' },
        { marca: 'Chevrolet', modelo: 'Chevrolet Onix Turbo', preco: 'R$ 19.800', img: 'https://carango.com.br/f.php?w=810&h=520&cc=0&zc=1&src=https://carango.nyc3.digitaloceanspaces.com/images/veiculos/2024/06/chevrolet-onix-2022-1-0-turbo-flex-lt-4p-automatico-124677-6rlym2.jpg' },
        { marca: 'Hyundai', modelo: 'Hyundai HB20 Platinum', preco: 'R$ 20.300', img: 'https://s3.sa-east-1.amazonaws.com/revista.mobiauto/Hyundai/HB20/2024/Platinum+Plus/Hyundai+HB20+Platinum+Plus+2024+dianteira+esquerda.jpg' },
        { marca: 'Renault', modelo: 'Renault Sandero Stepway', preco: 'R$ 11.520', img: 'https://img2.icarros.com/dbimg/imgadicionalnoticia/4/91910_1.jpg' },
        { marca: 'Fiat', modelo: 'Fiat Pulse Audace', preco: 'R$ 25.900', img: 'https://d1t2mcbeq6l8bw.cloudfront.net/img/leiloes/3032/lotes/217749/00000.jpg' },
        { marca: 'Ford', modelo: 'Ford Bronco Sport', preco: 'R$ 38.520', img: 'https://acroadtrip.blob.core.windows.net/publicaciones-imagenes/Small/ford/bronco-sport/mx/RT_PU_79efe53041734ace94561f8b09eac003.webp' },
        { marca: 'Chevrolet', modelo: 'Chevrolet Tracker Premier', preco: 'R$ 12.500', img: 'https://ms.sbwebservices.net/photos/de3f52ad-5f9a-47fa-9722-5a8e4d3638e2.jpg?w=825&h=502' },
        { marca: 'Hyundai', modelo: 'Hyundai Tucson GL', preco: 'R$ 23.400', img: 'https://s3.ecompletocarros.dev/images/lojas/207/veiculos/142464/veiculoInfoVeiculoImagesMobile/vehicle_image_1682325047_d41d8cd98f00b204e9800998ecf8427e.jpeg' },
        { marca: 'Fiat', modelo: 'Fiat Fastback Limited', preco: 'R$ 35.700', img: 'https://autoentusiastas.com.br/ae/wp-content/uploads/2024/04/AE-Fiat-Fastback-Limited-byAbarth-CAPA-750x422.jpg' }
    ];

    const whatsappIcon = `<svg fill="currentColor" viewBox="0 0 24 24" style="width:20px;height:20px"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>`;

    // Botão flutuante
    document.getElementById('whatsapp-float').href = `https://wa.me/${WHATSAPP_NUMBER}`;

    const catalogo = document.getElementById('catalogo');

    carros.forEach(carro => {
        const mensagem = encodeURIComponent(
            `Olá! Tenho interesse em dar um lance no veículo:\n\n` +
            `🚗 *${carro.modelo}*\n` +
            `💰 Lance inicial: ${carro.preco}\n\n` +
            `Gostaria de mais informações!`
        );
        const link = `https://wa.me/${WHATSAPP_NUMBER}?text=${mensagem}`;

        catalogo.innerHTML += `
            <div class="card">
                <div class="img-box">
                    <img class="card-img" src="${carro.img}" alt="${carro.modelo}">
                </div>
                <div class="content">
                    <span class="marca-tag">${carro.marca}</span>
                    <h3 class="modelo">${carro.modelo}</h3>
                    <div class="preco-box">
                        <span class="preco-label">LANCE INICIAL</span>
                        <span class="preco-valor">${carro.preco}</span>
                    </div>
                    <a href__="${link}" target="_blank" class="btn-lance">
                        ${whatsappIcon}
                        DAR LANCE
                    </a>
                </div>
            </div>
        `;
    });
</script>

</body>
</html>
