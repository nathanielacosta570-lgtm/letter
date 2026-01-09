<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A letter for my Love</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Quicksand:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --deep-purple: #4b0082;
            --soft-purple: #7b2cbf;
            --bg-gradient: linear-gradient(180deg, #f3e5f5 0%, #e1bee7 100%);
            --white-glass: rgba(255, 255, 255, 0.9);
        }

        body {
            margin: 0;
            padding: 0;
            background: var(--bg-gradient);
            font-family: 'Quicksand', sans-serif;
            color: #2d004d;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        /* Smooth Reveal Animation */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 1.2s ease-out;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        header {
            text-align: center;
            padding: 60px 20px 30px;
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.5rem;
            color: var(--deep-purple);
            margin: 0;
            letter-spacing: 1px;
        }

        .container {
            width: 90%;
            max-width: 700px;
            margin-bottom: 50px;
        }

        .letter-content {
            background: var(--white-glass);
            padding: 45px;
            border-radius: 30px;
            box-shadow: 0 20px 40px rgba(75, 0, 130, 0.1);
            line-height: 1.8;
            font-size: 1.15rem;
            border: 1px solid rgba(255, 255, 255, 0.3);
            white-space: pre-line; /* Preserves your paragraph breaks */
        }

        .ps-text {
            margin-top: 30px;
            font-weight: 600;
            color: var(--soft-purple);
            font-size: 1.2rem;
            font-style: italic;
        }

        /* Photo Gallery */
        .gallery-title {
            text-align: center;
            font-family: 'Dancing Script', cursive;
            font-size: 2.5rem;
            color: var(--deep-purple);
            margin: 60px 0 30px;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
            width: 100%;
            margin-bottom: 100px;
        }

        .gallery-grid img {
            width: 100%;
            height: 350px;
            object-fit: cover;
            border-radius: 20px;
            border: 8px solid white;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            transition: transform 0.4s ease;
        }

        .gallery-grid img:hover {
            transform: scale(1.03) rotate(1deg);
        }

        footer {
            margin-bottom: 30px;
            font-size: 0.9rem;
            color: var(--soft-purple);
            opacity: 0.8;
        }

        /* Heart decoration */
        .heart {
            color: #ff4d6d;
            font-size: 1.5rem;
            display: block;
            text-align: center;
            margin-top: 20px;
        }

        @media (max-width: 600px) {
            h1 { font-size: 2.5rem; }
            .letter-content { padding: 25px; font-size: 1rem; }
        }
    </style>
</head>
<body>

    <header class="reveal">
        <h1>A letter for my Love</h1>
    </header>

    <div class="container reveal">
        <div class="letter-content">
Hi bebe, by the time I’m writing this you are asleep na. 

I know that you’re scared and confused with the way things are going. I know that it feels like the things that we do don’t matter anymore. And we doubt our own decisions. I want you to know that things will be okay bebe. I know it’s scary, and you feel burned out. But things will be better bebe. I know that you can do this bebe. and that we will get through this together. 

I know it seems like that we are held back by these circumstances. And that sometimes we get these thoughts that nothing we do will change it, and that it doesn’t matter. 

Im writing this to tell you bebe that we are held back by our own minds by the limitations that we set to our selves. And I believe in you and with the things that you can do. Because you are the most hardworking and smartest person I know bebe. An example bebe is when you completely edited yung magazine kahit na you had no help. 

I believe in you bebe. The whole world could be against you I will be here with you supporting you with every step you take on this journey we call life. I want you to know that I will never ever stop supporting you bebe. I will always be here for you bebe. 

I love you bebe I always will, nothings will ever change that.

<span class="ps-text">P.s. I love you bebe</span>
<span class="heart">❤</span>
        </div>
    </div>

    <h2 class="gallery-title reveal">Our Memories</h2>
    
    <div class="container gallery-grid">
        <img src="https://i.imgur.com/CmWqwh2.jpeg" alt="Us" class="reveal">
        <img src="https://i.imgur.com/gd2OKes.jpeg" alt="Us" class="reveal">
        <img src="https://i.imgur.com/EeXcwoh.jpeg" alt="Us" class="reveal">
    </div>

    <footer class="reveal">Created with love by you.</footer>

    <script>
        // Reveal elements on scroll or load
        const observerOptions = {
            threshold: 0.1
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.reveal').forEach(el => {
            observer.observe(el);
        });

        // Trigger the first few immediately
        window.onload = () => {
            document.querySelectorAll('.reveal').forEach((el, index) => {
                setTimeout(() => {
                    el.classList.add('active');
                }, index * 200);
            });
        };
    </script>
</body>
</html>
