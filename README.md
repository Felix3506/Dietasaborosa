# Dietasaborosa
Perca peso de forma saudável e natural 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Dieta Perfeita - Perca 10KG em 8 Semanas</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Roboto', sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #0c7b93 0%, #00a8cc 50%, #27496d 100%);
            color: #333;
            line-height: 1.6;
            position: relative;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            text-align: center;
            padding: 40px 0;
            color: white;
        }
        
        header h1 {
            font-size: 3.2rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            font-weight: 800;
            font-family: 'Montserrat', sans-serif;
        }
        
        header .subtitle {
            font-size: 1.8rem;
            margin-bottom: 10px;
            font-weight: 600;
        }
        
        header p {
            font-size: 1.4rem;
            max-width: 800px;
            margin: 0 auto;
            font-weight: 500;
        }
        
        .content {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin: 30px 0;
        }
        
        .ebook-image {
            flex: 1;
            min-width: 300px;
            text-align: center;
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            align-self: center;
            position: relative;
        }
        
        .ebook-image img {
            max-width: 100%;
            height: auto;
            border-radius: 10px;
            transition: transform 0.5s ease;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }
        
        .ebook-image img:hover {
            transform: scale(1.05);
        }
        
        .sticker {
            position: absolute;
            top: -15px;
            right: -15px;
            background: #ff6b6b;
            color: white;
            padding: 15px;
            border-radius: 50%;
            font-weight: bold;
            transform: rotate(15deg);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: rotate(15deg) scale(1); }
            50% { transform: rotate(15deg) scale(1.1); }
            100% { transform: rotate(15deg) scale(1); }
        }
        
        .sales-content {
            flex: 1;
            min-width: 300px;
            background: white;
            border-radius: 15px;
            padding: 35px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
        }
        
        .sales-content h2 {
            color: #27496d;
            margin-bottom: 20px;
            font-size: 2rem;
            font-weight: 700;
        }
        
        .benefits {
            margin: 25px 0;
        }
        
        .benefit-item {
            display: flex;
            align-items: center;
            margin-bottom: 18px;
            padding: 12px;
            background: #f8f9fa;
            border-radius: 8px;
            transition: transform 0.3s ease;
        }
        
        .benefit-item:hover {
            transform: translateX(5px);
            background: #e9ecef;
        }
        
        .benefit-item i {
            color: #00a8cc;
            font-size: 1.8rem;
            margin-right: 15px;
            min-width: 35px;
        }
        
        .price-container {
            text-align: center;
            margin: 30px 0;
            padding: 20px;
            background: linear-gradient(135deg, #27496d 0%, #0c7b93 100%);
            border-radius: 15px;
            color: white;
        }
        
        .old-price {
            text-decoration: line-through;
            color: #f8f9fa;
            font-size: 1.4rem;
            opacity: 0.8;
        }
        
        .new-price {
            font-size: 3.2rem;
            color: #ffdd00;
            font-weight: 800;
            margin: 10px 0;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .installments {
            font-size: 1.2rem;
            margin-top: 10px;
        }
        
        .payment-buttons {
            display: flex;
            flex-direction: column;
            gap: 20px;
            margin-top: 35px;
        }
        
        .btn {
            display: block;
            padding: 22px 25px;
            text-align: center;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.3rem;
            text-decoration: none;
            transition: all 0.4s ease;
            cursor: pointer;
        }
        
        .btn-primary {
            background: #ff6b6b;
            color: white;
            border: none;
            box-shadow: 0 5px 20px rgba(255, 107, 107, 0.5);
            font-weight: 700;
        }
        
        .btn-primary:hover {
            background: #ff8e8e;
            transform: translateY(-5px) scale(1.03);
            box-shadow: 0 10px 25px rgba(255, 107, 107, 0.7);
        }
        
        .btn-secondary {
            background: #f8f9fa;
            color: #27496d;
            border: 3px solid #ff6b6b;
            font-weight: 700;
        }
        
        .btn-secondary:hover {
            background: #e9ecef;
            transform: translateY(-5px);
            box-shadow: 0 7px 15px rgba(0, 0, 0, 0.1);
        }
        
        .whatsapp-btn {
            background: #25D366;
            color: white;
            border: none;
            box-shadow: 0 5px 20px rgba(37, 211, 102, 0.5);
            font-weight: 700;
        }
        
        .whatsapp-btn:hover {
            background: #20bd5c;
            transform: translateY(-5px) scale(1.03);
            box-shadow: 0 10px 25px rgba(37, 211, 102, 0.7);
        }
        
        .guarantee {
            text-align: center;
            margin: 25px 0;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 15px;
            border-left: 5px solid #27496d;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }
        
        .guarantee i {
            color: #27496d;
            font-size: 2.5rem;
        }
        
        .section-title {
            text-align: center;
            color: white;
            margin: 50px 0 30px;
            font-size: 2.5rem;
            font-weight: 700;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .testimonials {
            background: white;
            border-radius: 15px;
            padding: 40px;
            margin: 40px 0;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
        }
        
        .testimonials h2 {
            text-align: center;
            color: #27496d;
            margin-bottom: 40px;
            font-size: 2.2rem;
        }
        
        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }
        
        .testimonial {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            border-left: 5px solid #00a8cc;
            transition: transform 0.3s ease;
        }
        
        .testimonial:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .testimonial p {
            font-style: italic;
            margin-bottom: 15px;
            font-size: 1.1rem;
        }
        
        .testimonial .author {
            font-weight: bold;
            color: #27496d;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .author img {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            object-fit: cover;
        }
        
        .faq {
            background: white;
            border-radius: 15px;
            padding: 40px;
            margin: 40px 0;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
        }
        
        .faq h2 {
            text-align: center;
            color: #27496d;
            margin-bottom: 40px;
            font-size: 2.2rem;
        }
        
        .faq-item {
            margin-bottom: 25px;
            border-bottom: 1px solid #e9ecef;
            padding-bottom: 15px;
        }
        
        .faq-question {
            font-weight: 700;
            color: #27496d;
            margin-bottom: 10px;
            font-size: 1.2rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .faq-question i {
            color: #00a8cc;
        }
        
        .faq-answer {
            color: #555;
            line-height: 1.6;
        }
        
        .bonus-section {
            background: linear-gradient(135deg, #27496d 0%, #0c7b93 100%);
            border-radius: 15px;
            padding: 40px;
            margin: 40px 0;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            color: white;
            text-align: center;
        }
        
        .bonus-section h2 {
            margin-bottom: 30px;
            font-size: 2.2rem;
        }
        
        .bonus-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-top: 30px;
        }
        
        .bonus-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 25px;
            border-radius: 15px;
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease;
        }
        
        .bonus-item:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.15);
        }
        
        .bonus-item i {
            font-size: 3rem;
            color: #ffdd00;
            margin-bottom: 15px;
        }
        
        .bonus-item h3 {
            margin-bottom: 15px;
            font-size: 1.4rem;
        }
        
        .video-container {
            margin: 40px 0;
            text-align: center;
        }
        
        .video-container h2 {
            color: white;
            margin-bottom: 20px;
            font-size: 2.2rem;
            text-align: center;
        }
        
        .video-wrapper {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
            border-radius: 15px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
            max-width: 800px;
            margin: 0 auto;
        }
        
        .video-wrapper iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }
        
        .cta-section {
            text-align: center;
            padding: 60px 0;
            color: white;
        }
        
        .cta-section h2 {
            font-size: 2.8rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .cta-section p {
            font-size: 1.4rem;
            max-width: 800px;
            margin: 0 auto 40px;
        }
        
        footer {
            text-align: center;
            padding: 40px 0;
            color: white;
            font-size: 1rem;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 15px;
            margin-top: 40px;
        }
        
        /* Novos elementos adicionados */
        .floating-cta {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
            animation: float 3s ease-in-out infinite;
        }
        
        .floating-whatsapp {
            position: fixed;
            bottom: 90px;
            right: 20px;
            z-index: 1000;
            animation: pulse-whatsapp 2s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }
        
        @keyframes pulse-whatsapp {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        
        .urgency-counter {
            background: #ff6b6b;
            color: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            margin: 20px 0;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }
        
        .counter {
            font-size: 1.8rem;
            font-weight: bold;
            margin: 10px 0;
        }
        
        .video-testimonials {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }
        
        .video-testimonial {
            background: #f8f9fa;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .video-testimonial video {
            width: 100%;
            height: auto;
            display: block;
        }
        
        .testimonial-info {
            padding: 15px;
        }
        
        .email-capture {
            background: white;
            padding: 30px;
            border-radius: 15px;
            margin: 40px 0;
            text-align: center;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
        }
        
        .email-capture h3 {
            color: #27496d;
            margin-bottom: 20px;
        }
        
        .email-form {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            max-width: 500px;
            margin: 0 auto;
        }
        
        .email-form input {
            flex: 1;
            min-width: 250px;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 50px;
            font-size: 1rem;
        }
        
        .email-form button {
            padding: 15px 25px;
            background: #ff6b6b;
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }
        
        .email-form button:hover {
            background: #ff8e8e;
        }
        
        .exit-popup {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }
        
        .popup-content {
            background: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            max-width: 500px;
            width: 90%;
            position: relative;
        }
        
        .close-popup {
            position: absolute;
            top: 10px;
            right: 15px;
            font-size: 1.5rem;
            cursor: pointer;
            color: #777;
        }
        
        .whatsapp-section {
            background: rgba(37, 211, 102, 0.1);
            border: 2px solid #25D366;
            border-radius: 15px;
            padding: 30px;
            margin: 40px 0;
            text-align: center;
        }
        
        .whatsapp-section h3 {
            color: #25D366;
            margin-bottom: 20px;
            font-size: 1.8rem;
        }
        
        .whatsapp-section p {
            margin-bottom: 20px;
            font-size: 1.1rem;
        }
        
        @media (max-width: 768px) {
            header h1 {
                font-size: 2.5rem;
            }
            
            .content {
                flex-direction: column;
            }
            
            .new-price {
                font-size: 2.5rem;
            }
            
            .btn {
                padding: 18px 20px;
                font-size: 1.1rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .floating-cta {
                bottom: 10px;
                right: 10px;
                left: 10px;
            }
            
            .floating-cta .btn {
                width: 100%;
            }
            
            .floating-whatsapp {
                bottom: 80px;
                right: 10px;
            }
            
            .floating-whatsapp .btn {
                width: auto;
                padding: 15px 20px;
            }
        }
        
        @media (max-width: 480px) {
            header h1 {
                font-size: 2rem;
            }
            
            header p {
                font-size: 1.1rem;
            }
            
            .sales-content, .ebook-image, .testimonials, .faq, .bonus-section {
                padding: 20px;
            }
            
            .new-price {
                font-size: 2rem;
            }
            
            .testimonial-grid, .bonus-grid {
                grid-template-columns: 1fr;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .cta-section h2 {
                font-size: 2rem;
            }
            
            .cta-section p {
                font-size: 1.1rem;
            }
            
            .floating-whatsapp .btn {
                font-size: 0.9rem;
                padding: 12px 15px;
            }
            
            .floating-whatsapp .btn i {
                margin-right: 5px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>A DIETA PERFEITA</h1>
            <p class="subtitle">Perca 10KG em 8 semanas de forma saudável e duradoura</p>
            <p>GUIA PRÁTICO DE EMAGRECIMENTO</p>
        </header>
        
        <div class="content">
            <div class="ebook-image">
                <div class="sticker">OFERTA<br>ÚNICA</div>
                <img src="https://images.unsplash.com/photo-1517686469429-8bdb88b9f907?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=600&q=80" alt="A Dieta Perfeita - E-book">
            </div>
            
            <div class="sales-content">
                <h2>O que você vai descobrir neste e-book?</h2>
                <p>Este não é apenas mais um guia de dieta. É um sistema comprovado que vai revolucionar sua relação com a alimentação e transformar seu corpo.</p>
                
                <div class="benefits">
                    <div class="benefit-item">
                        <i class="fas fa-weight"></i>
                        <span>Plano para perder 10KG em 8 semanas de forma saudável</span>
                    </div>
                    <div class="benefit-item">
                        <i class="fas fa-utensils"></i>
                        <span>Cardápios completos e receitas saborosas</span>
                    </div>
                    <div class="benefit-item">
                        <i class="fas fa-heart"></i>
                        <span>Método que prioriza sua saúde e bem-estar</span>
                    </div>
                    <div class="benefit-item">
                        <i class="fas fa-clock"></i>
                        <span>Plano de exercícios que exigem apenas 20 minutos por dia</span>
                    </div>
                    <div class="benefit-item">
                        <i class="fas fa-brain"></i>
                        <span>Estratégias para manter o peso após o emagrecimento</span>
                    </div>
                    <div class="benefit-item">
                        <i class="fab fa-whatsapp"></i>
                        <span>Acesso ao grupo exclusivo no WhatsApp para suporte</span>
                    </div>
                </div>
                
                <div class="price-container">
                    <p class="old-price">De R$ 197,00</p>
                    <p class="new-price">R$ 47,00</p>
                    <p class="installments">Ou em 12x de R$ 4,65 no cartão</p>
                </div>
                
                <div class="payment-buttons">
                    <a href="https://pag.ae/7_ZaY3ups" class="btn btn-primary">QUERO EMAGRECER AGORA!</a>
                    <a href="https://pag.ae/7_ZaY3ups" class="btn btn-secondary">Comprar com Cartão de Crédito</a>
                    <a href="https://wa.me/message/3BL4QA2CPXWNI1" class="btn whatsapp-btn" target="_blank">
                        <i class="fab fa-whatsapp"></i> TIRE SUAS DÚVIDAS NO WHATSAPP
                    </a>
                </div>
                
                <div class="guarantee">
                    <i class="fas fa-shield-alt"></i>
                    <p>Garantia incondicional de 7 dias! Se não ficar satisfeito, devolvemos seu dinheiro.</p>
                </div>
            </div>
        </div>
        
        <div class="whatsapp-section">
            <h3><i class="fab fa-whatsapp"></i> Participe do nosso Grupo Exclusivo</h3>
            <p>Entre para nossa comunidade no WhatsApp e receba suporte direto, dicas exclusivas e motivação diária para alcançar seus objetivos!</p>
            <a href="https://wa.me/message/3BL4QA2CPXWNI1" class="btn whatsapp-btn" target="_blank">
                <i class="fab fa-whatsapp"></i> ENTRAR NO GRUPO AGORA
            </a>
        </div>
        
        <div class="video-container">
            <h2>Veja como funciona o método</h2>
            <div class="video-wrapper">
                <iframe src="https://www.youtube.com/embed/O6rPQ-6MKck" title="Método A Dieta Perfeita" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
            </div>
        </div>
        
        <h2 class="section-title">DEPOIMENTOS DE QUEM JÁ SEGUIU O MÉTODO</h2>
        
        <div class="testimonials">
            <div class="testimonial-grid">
                <div class="testimonial">
                    <p>"Seguindo o método A Dieta Perfeita, perdi 12kg em 10 semanas. O melhor é que não passei fome e me sinto muito mais disposta!"</p>
                    <p class="author">
                        <img src="https://randomuser.me/api/portraits/women/43.jpg" alt="Foto de Ana">
                        Ana Silva, 38 anos
                    </p>
                </div>
                <div class="testimonial">
                    <p>"Depois de tentar diversas dietas sem sucesso, finalmente encontrei um método que se adaptou à minha rotina. Perdi 10kg e mantive o peso!"</p>
                    <p class="author">
                        <img src="https://randomuser.me/api/portraits/men/22.jpg" alt="Foto de Carlos">
                        Carlos Oliveira, 42 anos
                    </p>
                </div>
                <div class="testimonial">
                    <p>"As receitas são deliciosas e fáceis de preparar. Nem senti que estava de dieta. Em 2 meses alcancei meu peso ideal!"</p>
                    <p class="author">
                        <img src="https://randomuser.me/api/portraits/women/65.jpg" alt="Foto de Mariana">
                        Mariana Santos, 35 anos
                    </p>
                </div>
            </div>
        </div>
        
        <h2 class="section-title">BÔNUS EXCLUSIVOS</h2>
        
        <div class="bonus-section">
            <p>Adquirindo agora, você recebe GRATUITAMENTE estes bônus exclusivos:</p>
            
            <div class="bonus-grid">
                <div class="bonus-item">
                    <i class="fas fa-video"></i>
                    <h3>Vídeo Aulas Complementares</h3>
                    <p>Acesso ao vídeo exclusivo com demonstrações</p>
                </div>
                <div class="bonus-item">
                    <i class="fas fa-list-alt"></i>
                    <h3>Planilha de Progresso</h3>
                    <p>Para acompanhar seu emagrecimento passo a passo</p>
                </div>
                <div class="bonus-item">
                    <i class="fab fa-whatsapp"></i>
                    <h3>Grupo no WhatsApp</h3>
                    <p>Acesso a comunidade de apoio no WhatsApp</p>
                </div>
                <div class="bonus-item">
                    <i class="fas fa-utensil-spoon"></i>
                    <h3>E-book de Receitas Extra</h3>
                    <p>50 receitas adicionais para variar seu cardápio</p>
                </div>
            </div>
        </div>
        
        <h2 class="section-title">PERGUNTAS FREQUENTES</h2>
        
        <div class="faq">
            <div class="faq-item">
                <div class="faq-question"><i class="fas fa-question-circle"></i> Preciso fazer exercícios intensos?</div>
                <div class="faq-answer">Não! O plano inclui atividades físicas leves que podem ser feitas em casa, com apenas 20 minutos por dia.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question"><i class="fas fa-question-circle"></i> As receitas usam ingredientes caros?</div>
                <div class="faq-answer">Não! Todas as receitas foram desenvolvidas com ingredientes acessíveis e fáceis de encontrar.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question"><i class="fas fa-question-circle"></i> Posso adaptar a dieta para restrições alimentares?</div>
                <div class="faq-answer">Sim! O método oferece opções para vegetarianos, intolerantes à lactose e glúten.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question"><i class="fas fa-question-circle"></i> Como acesso o material após a compra?</div>
                <div class="faq-answer">Após a confirmação do pagamento, você receberá um e-mail com acesso à área de membros e todos os materiais.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question"><i class="fas fa-question-circle"></i> Como acesso o grupo do WhatsApp?</div>
                <div class="faq-answer">Após a confirmação da compra, você receberá um e-mail com o link de acesso: <a href="https://wa.me/message/3BL4QA2CPXWNI1" style="color: #00a8cc;">Clique aqui para acessar o grupo</a></div>
            </div>
        </div>
        
        <div class="cta-section">
            <h2>TRANSFORME SEU CORPO E SUA SAÚDE!</h2>
            <p>Não espere mais para conquistar o corpo dos seus sonhos. Comece hoje sua jornada de emagrecimento!</p>
            <a href="https://pag.ae/7_ZaY3ups" class="btn btn-primary">QUERO COMECAR AGORA!</a>
            <p style="margin-top: 20px;">Ou entre em contato conosco pelo WhatsApp:</p>
            <a href="https://wa.me/message/3BL4QA2CPXWNI1" class="btn whatsapp-btn" style="margin-top: 10px;">
                <i class="fab fa-whatsapp"></i> FALAR NO WHATSAPP
            </a>
        </div>
        
        <footer>
            <p>© 2023 - A Dieta Perfeita - Todos os direitos reservados</p>
            <p>Política de Privacidade | Termos de Uso</p>
            <p>Contato: contato@adietaperfeita.com | <a href="https://wa.me/message/3BL4QA2CPXWNI1" style="color: white;">WhatsApp</a></p>
        </footer>
    </div>

    <!-- Botão flutuante do WhatsApp -->
    <div class="floating-whatsapp">
        <a href="https://wa.me/message/3BL4QA2CPXWNI1" class="btn whatsapp-btn" target="_blank">
            <i class="fab fa-whatsapp"></i> GRUPO WHATSAPP
        </a>
    </div>

    <!-- Botão flutuante de CTA principal -->
    <div class="floating-cta">
        <a href="https://pag.ae/7_ZaY3ups" class="btn btn-primary">QUERO EMAGRECER AGORA!</a>
    </div>

    <script>
        // Contador de urgência
        document.addEventListener('DOMContentLoaded', function() {
            // Simular contador de vendas
            let salesCount = 127;
            let countElement = document.createElement('div');
            countElement.className = 'urgency-counter';
            countElement.innerHTML = `
                <p>🔥 <strong>ÚLTIMAS VAGAS DISPONÍVEIS!</strong> 🔥</p>
                <p>Já foram vendidas <span class="counter">${salesCount}</span> cópias hoje!</p>
            `;
            document.querySelector('.price-container').after(countElement);
            
            // Popup de saída
            document.addEventListener('mouseout', function(event) {
                if (event.clientY < 5) {
                    document.getElementById('exit-popup').style.display = 'flex';
                }
            });
            
            document.querySelector('.close-popup').addEventListener('click', function() {
                document.getElementById('exit-popup').style.display = 'none';
            });
        });
    </script>

    <!-- Popup de saída -->
    <div id="exit-popup" class="exit-popup">
        <div class="popup-content">
            <span class="close-popup">&times;</span>
            <h3>Espere! Não vá embora ainda!</h3>
            <p>Esta oferta especial está disponível por tempo limitado.</p>
            <p>Garanta agora mesmo o método que já ajudou centenas de pessoas a emagrecer de forma saudável!</p>
            <a href="https://pag.ae/7_ZaY3ups" class="btn btn-primary" style="margin: 20px 0;">QUERO GARANTIR AGORA!</a>
            <p>Ou entre no nosso grupo do WhatsApp para tirar dúvidas:</p>
            <a href="https://wa.me/message/3BL4QA2CPXWNI1" class="btn whatsapp-btn">
                <i class="fab fa-whatsapp"></i> ENTRAR NO GRUPO
            </a>
        </div>
    </div>
</body>
</html>
