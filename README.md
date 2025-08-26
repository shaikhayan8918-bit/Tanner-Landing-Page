# Tanner-Landing-Page\
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pain Psychotherapy Canada | Retrain Your Brain, Eliminate Chronic Pain</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* CSS Reset */
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #121826;
            color: #E0E0E0;
            line-height: 1.7;
            -webkit-font-smoothing: antialiased;
        }

        /* Main Container & Section Styling */
        .container {
            width: 100%;
            max-width: 750px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 60px 0;
            text-align: center;
        }

        /* Typography */
        h1, h2, h3 {
            line-height: 1.2;
            font-weight: 700;
            color: #FFFFFF;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        h2 {
            font-size: 2rem;
            margin-bottom: 2rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid #3a86ff;
            display: inline-block;
        }

        p {
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
            max-width: 650px;
            margin-left: auto;
            margin-right: auto;
        }

        .preheader {
            font-size: 1rem;
            font-weight: 600;
            color: #3a86ff;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .subheader {
            font-size: 1.2rem;
            color: #b0b0b0;
            max-width: 600px;
            margin: 0 auto 2rem auto;
        }
        
        strong, b {
            font-weight: 700;
            color: #FFFFFF;
        }

        /* VSL (Video Sales Letter) Section */
        .vsl-container {
            margin: 2rem auto 1.5rem auto;
            cursor: pointer;
            display: block;
            width: 100%;
            max-width: 500px;
            text-decoration: none;
        }

        .vsl-thumbnail {
            background-color: #000;
            border: 2px solid #4A5568;
            border-radius: 12px;
            padding: 2rem;
            position: relative;
            aspect-ratio: 16 / 9;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease-in-out, box-shadow 0.2s ease-in-out;
        }
        
        .vsl-thumbnail:hover {
            transform: scale(1.03);
            box-shadow: 0 0 25px rgba(58, 134, 255, 0.3);
        }

        .play-button {
            width: 80px;
            height: 80px;
            background-color: rgba(58, 134, 255, 0.8);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(5px);
        }

        .play-button svg {
            width: 40px;
            height: 40px;
            fill: #FFFFFF;
            margin-left: 5px;
        }

        .vsl-text {
            margin-top: 1rem;
            font-size: 1rem;
            font-weight: 600;
            color: #E0E0E0;
        }

        /* CTA Button */
        .cta-button {
            display: inline-block;
            background: linear-gradient(90deg, #3a86ff 0%, #8338ec 100%);
            color: #FFFFFF;
            padding: 18px 36px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.1rem;
            border: none;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(58, 134, 255, 0.4);
        }

        /* Bullets */
        .benefits-list {
            list-style: none;
            text-align: left;
            max-width: 600px;
            margin: 2rem auto;
        }

        .benefits-list li {
            display: flex;
            align-items: flex-start;
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .benefits-list .icon {
            flex-shrink: 0;
            margin-right: 15px;
            color: #3a86ff;
            width: 24px;
            height: 24px;
            margin-top: 4px;
        }
        
        /* Offer Section */
        .offer-box {
            background-color: #1a2233;
            border: 1px solid #3a86ff;
            border-radius: 12px;
            padding: 2rem;
            margin-top: 2rem;
        }
        
        .price-item {
            margin-bottom: 1rem;
        }
        
        .price-item:last-child {
            margin-bottom: 2rem;
        }

        .price-label {
            font-weight: 600;
            color: #E0E0E0;
        }

        .price-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: #FFFFFF;
        }

        .risk-reversal {
            font-style: italic;
            color: #b0b0b0;
            margin-top: 1.5rem;
            margin-bottom: 1.5rem;
        }
        
        .urgency {
             margin-top: 1.5rem;
             font-weight: 600;
        }

        /* FAQ Section */
        .faq-item {
            text-align: left;
            margin-bottom: 2rem;
            border-bottom: 1px solid #2a354b;
            padding-bottom: 1.5rem;
        }
        
        .faq-item:last-child {
            border-bottom: none;
        }

        .faq-question {
            font-size: 1.2rem;
            font-weight: 600;
            color: #FFFFFF;
            margin-bottom: 0.5rem;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            h2 {
                font-size: 1.75rem;
            }
            p, .subheader {
                font-size: 1rem;
            }
            section {
                padding: 40px 0;
            }
            .play-button {
                width: 60px;
                height: 60px;
            }
            .play-button svg {
                width: 30px;
                height: 30px;
            }
        }
    </style>
</head>
<body>

    <!-- HERO SECTION -->
    <section id="hero">
        <div class="container">
            <p class="preheader">For Canadians living with chronic pain the medical system has failed</p>
            <h1>Retrain Your Brain to Eliminate Chronic Pain... Using a Proven Psychological Framework That Works Where Pills and Procedures Have Failed.</h1>
            <p class="subheader">And finally get your life back *without* endless specialist appointments, invasive treatments, or being told "it's all in your head."</p>

            <a href="https://docs.google.com/document/d/1NOzjBT4rITD_NPbnFCEVv9Zmp9HlBzRRAA3ScsSs3AA/edit?usp=sharing" target="_blank" class="vsl-container">
                <div class="vsl-thumbnail">
                    <div class="play-button">
                        <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"></path></svg>
                    </div>
                </div>
                <p class="vsl-text">Click Here To See The: VSL I WROTE FOR YOU</p>
            </a>

            <a href="#offer" class="cta-button">Book My Free 20-Minute Consultation</a>
        </div>
    </section>

    <!-- PROBLEM IDENTIFICATION -->
    <section id="problem">
        <div class="container">
            <h2>Does Any of This Sound Familiar?</h2>
            <p>The pain is a constant, unwelcome guest. That deep ache in your back, the burning signals of fibromyalgia, the skull-splitting migraines that ruin your days.</p>
            <p>You've done everything you were told to do.</p>
            <p>You've seen the physicians, the physiotherapists, the chiropractors. You've tried the medications that promised relief but delivered side effects. You've had the scans, the tests, the needles... only for the results to come back "normal."</p>
            <p>Yet the pain is screamingly real.</p>
            <p>Friends and family try to understand, but they can't. The frustration mounts. You feel invalidated, exhausted, and maybe even a little bit broken.</p>
            <p>The worst part? That quiet, creeping fear that this is it. That this is your life now. A life planned around pain, avoiding activities you once loved, watching from the sidelines.</p>
            <p>But what if the pain isn't coming from where everyone has been looking?</p>
        </div>
    </section>

    <!-- ORIGIN STORY -->
    <section id="origin">
        <div class="container">
            <h2>Why The 'Find It, Fix It' Medical Model Fails Most Chronic Pain Sufferers</h2>
            <p>For decades, medicine has treated pain with a simple model: find the structural problem in the body, then fix it with a procedure, a pill, or an injection.</p>
            <p>If you have back pain, they look for a "bad" disc. If you have migraines, they look for a chemical imbalance.</p>
            <p>This works for acute injuries—like a broken bone. But for chronic pain, it's a catastrophic failure. Studies now show that many common surgeries and injections for chronic pain perform no better than a placebo.</p>
            <p>Why? Because they're looking in the wrong place.</p>
            <p>The breakthrough discovery is this: <strong>most chronic pain is learned.</strong> It's a misfiring "danger" signal that gets stuck in the ON position in your brain and nervous system.</p>
            <p>Think of it like an oversensitive car alarm. It's supposed to go off for a real threat, but right now, it's blaring at a leaf falling on the windshield. The alarm itself is real—the noise is deafening—but the danger is not.</p>
            <p>This means the pain you feel is 100% real. But its source isn't a permanently damaged body part. It's a brain that needs to be retrained to feel safe again.</p>
        </div>
    </section>

    <!-- SOLUTION REVELATION -->
    <section id="solution">
        <div class="container">
            <h2>Introducing: Pain Reprocessing Therapy (PRT)</h2>
            <p>This is the method that's teaching the brain to turn off the false alarm. It's a psychological and somatic approach that directly targets the root cause: the brain's misinterpretation of safe signals from the body as dangerous.</p>
            <p>And the results are staggering. In a groundbreaking study on chronic back pain funded by the NIH:</p>
            <p><strong>66% of participants were pain-free or nearly pain-free after nine sessions.</strong></p>
            <p><strong>98% had at least some reduction in their pain.</strong></p>
            <p>This isn't about "coping" with pain. It's about eliminating it. Here's how it works:</p>
            
            <ul class="benefits-list">
                <li>
                    <span class="icon">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </span>
                    <div>
                        <strong>Learn Somatic Tracking</strong> to listen to your body's true signals... so you can confidently distinguish between a real physical issue and a harmless, brain-generated false alarm, becoming someone who trusts their body again.
                    </div>
                </li>
                <li>
                    <span class="icon">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </span>
                    <div>
                        <strong>Use Graded Exposure</strong> to safely re-engage with activities you've been avoiding... sending powerful "I am safe" messages back to your brain, reclaiming your identity as an active, capable person—not a patient.
                    </div>
                </li>
                <li>
                    <span class="icon">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
                    </span>
                    <div>
                        <strong>Access 30+ Worksheets & 60+ Somatic Practices</strong> to build your personal toolkit... giving you the power to regulate your nervous system and dial down pain signals anytime, anywhere, making you self-sufficient in your own healing.
                    </div>
                </li>
            </ul>
        </div>
    </section>

    <!-- PRODUCT INTRODUCTION -->
    <section id="product">
        <div class="container">
            <h2>Your Path Forward: Pain Psychotherapy Canada</h2>
            <p>This isn't just a theory you read about online. It's a structured, guided, and supportive program designed to help you apply these principles and get lasting relief.</p>
            <p>We built this service specifically for people who have been let down by the traditional system.</p>
            <p>Tired of waiting rooms and driving to appointments? <strong>Our therapy is available virtually across all of Canada, with in-person options in Calgary.</strong></p>
            <p>Skeptical of one-size-fits-all solutions? <strong>Your therapist is trained in a suite of powerful mind-body tools (PRT, Polyvagal Theory, EMDR, Somatic Experiencing) to create a plan that fits YOU.</strong></p>
            <p>Feel like you're doing this alone? <strong>You get a library of resources, worksheets, and guided practices to support you every step of the way between sessions.</strong></p>
            <p>This is an investment in getting your life back. A single session often costs less than another round of ineffective treatments or another specialist visit that ends with, "We can't find anything wrong."</p>
        </div>
    </section>

    <!-- OFFER STRUCTURE -->
    <section id="offer">
        <div class="container">
            <h2>Here’s How To Get Started</h2>
            <div class="offer-box">
                <p>Your first step is to see if this is the right fit for you. No commitment. No pressure.</p>
                <div class="price-item">
                    <span class="price-label">Standard 50-Minute Therapy Session:</span>
                    <span class="price-value">CA$220</span>
                </div>
                <div class="price-item">
                    <span class="price-label">Extended 90-Minute EMDR or ART Session:</span>
                    <span class="price-value">CA$330</span>
                </div>
                 <div class="price-item">
                    <span class="price-label">Naturopathic Sessions:</span>
                    <span class="price-value">CA$175 – $250</span>
                </div>
                <p class="risk-reversal"><strong>Your journey begins with a completely free, no-obligation 20-minute virtual consultation.</strong> This is your chance to speak directly with a therapist, share your story, ask your most pressing questions, and decide if you feel comfortable with this approach. There is zero risk and zero pressure to continue.</p>
                <a href="#contact" class="cta-button">Book My Free 20-Minute Consultation Now</a>
                <p class="urgency">Due to high demand, our therapists' schedules are often booked weeks in advance. Booking your free consultation today is the fastest way to secure a potential spot and begin your journey out of pain.</p>
            </div>
        </div>
    </section>

    <!-- FAQ SECTION -->
    <section id="faq">
        <div class="container">
            <h2>Your Questions, Answered</h2>
            <div class="faq-item">
                <p class="faq-question">But my pain feels so PHYSICAL. How can a psychological approach possibly work?</p>
                <p>This is the most important question. The pain you feel is 100% real and 100% physical. We are not saying it's "in your head." What we're saying is that the *source* of the pain signal is often the brain, not a damaged body part. This approach honors the physical experience while targeting the root cause of the signal, which is why it works where other methods have failed.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">This seems expensive. Is it worth it?</p>
                <p>Consider the ongoing cost of NOT solving this problem: repeated co-pays for treatments that don't work, expensive medications, lost income from days you can't function, and the priceless cost of a life lived at half-capacity. This is an investment in a long-term solution to reclaim your health, career, and relationships.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">I'm scared that focusing on the pain will make it worse.</p>
                <p>That's a completely valid fear, and it shows how sensitive your system has become. Our approach is gentle and guided. It's not about "pushing through pain." It's about learning to observe the sensations from a place of safety, which calms the nervous system and actually *reduces* the pain signal over time.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">How long will this take?</p>
                <p>This isn't an overnight fix, but it is a path to lasting relief. While every person is different, the evidence is encouraging. The study that showed 66% of people becoming pain-free did so after an average of nine therapy sessions. The goal is not endless therapy; the goal is to give you the tools to heal so you can get on with your life.</p>
            </div>
            <p>Ready to see if a new approach can finally give you a new result?</p>
            <a href="#offer" class="cta-button">Book Your Free, No-Pressure Consultation</a>
        </div>
    </section>

</body>
</html>
