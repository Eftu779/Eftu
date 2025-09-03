# Eftu
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mohammad Abdur Rashid Eftu - Cyber Security Expert</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');

        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(-45deg, #0f0c29, #302b63, #24243e);
            background-size: 400% 400%;
            animation: gradient-animation 15s ease infinite;
            color: white;
            line-height: 1.6;
        }

        @keyframes gradient-animation {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Glassmorphism Effect for Sections */
        .glass-card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08);
            transition: all 0.3s ease-in-out;
        }

        .glass-card:hover {
            transform: translateY(-5px) scale(1.02);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2), 0 5px 10px rgba(0, 0, 0, 0.15);
        }

        /* Scroll Animation Styles */
        .animate-on-scroll {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease-out, transform 0.6s ease-out;
        }
        .animate-on-scroll.is-visible {
            opacity: 1;
            transform: translateY(0);
        }

        .scroll-to-top {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background-color: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 9999px;
            padding: 0.75rem;
            cursor: pointer;
            transition: all 0.3s ease-in-out;
            opacity: 0;
            visibility: hidden;
            z-index: 50;
        }
        .scroll-to-top.show {
            opacity: 1;
            visibility: visible;
        }
        #name-heading {
            font-family: 'Chalkduster', cursive;
        }
    </style>
</head>
<body class="selection:bg-white selection:text-black">
    <!-- Main Container -->
    <div class="container mx-auto px-4 sm:px-6 lg:px-8 py-16">

        <!-- Header -->
        <header class="text-center mb-24 animate-on-scroll">
            <div class="flex items-center justify-center space-x-4 mb-4">
                <!-- Stylized Avatar Placeholder -->
                <div class="relative h-28 w-28 sm:h-36 sm:w-36 rounded-full overflow-hidden p-1 bg-gradient-to-tr from-white to-gray-400 transform transition-transform duration-300 hover:scale-105">
                    <!-- Profile picture -->
                    <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAYEBAUEBAYFBQUGBgYHCg4JCw4KCQoNEggJBgoJChgJDEhTISwWHjYcHCg4KSssHRgqJCYyR3BQYHZjYl4y/9wBDAQsGBgYJCAUIChQoJR8gICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAg/wAARCAEAAQADASIAAhEBAxEB/8QAGwAAAgMBAQEAAAAAAAAAAAAAAgMAAQQFBgf/xAA5EAACAgEDAgMGAwYFAwUBAAABAgMRAAQFEiExUQYHEyJRYRQjMnGBkdEjQlJikRUzgsHRFjRj/8QAGQEBAQEBAQEBAAAAAAAAAAAAAAECAwQFBgH/xAAfEQEBAAIDAQACAwAAAAAAAAAAAQIRAyExEgRBUWEF/9oADAMBAAIRAxEAPwD7N0k+n6fG+n1q6W5Q/x95JgQG+7D+c8a0/Bv6H94+o6fI+Hq9G/q6fL0a9b0c03422vLd+l83X4z43jLqB0oY02lF05i86aA8+8/wBw/p+T4R8T6X8oP6JqC7Lp8m30eO4sT/j9e80l/A3v+4Q+wH94Xp3iBv9gP7z9M6m9B2gA2b/AG3g0/q42D2tXf8AeX4T6P1Q9f8A0kLz3P8AMc+e+yT+1d2a3S7c58jUa9lI87a9yL2bF/aLqNfA90+3n2aA5/eD2+e6/wB8P3g9zUaW+bI90+c2wP7jH94NfT3DqG+g3+Q2T5B1vHn0/Vz5F15yY2/j69xJ/gB981O8y6HqXwP/wCq/S9M9vP8tQf/A-d/B/r/N/q/u9T75y+Pq/0/n+q/wCf525fpX4f+b/t/wC3/D9VvP6X+h/J/zfp+v9F/Yf09+H/O/J/8AM/8Awf1v0/8AkL/5L+f/AMZ6Pr2X4/z9/wBv9D/d/B/bH74+m/j/AG33fBf3f3T2X9w/p+w/3eX7b/B/o+70+q7D735D6f+L+o/8A9T9R/T/0b/gPr/JfrfI9X29d+/wDjv+2fJ/Tf+V/mP0vR/07+j/L/U/yv6X/UfH6/N9t+b+b/APF/N6z/AK9/D/R+r/qX+U/B/Y+k+59O/r/APr/AOT/APWf/f63m/V/F/H/P7/AMH79/Z/q3+H/Gf9X+X/jfpP+0/oP3/AI32v1/r+p5Pp/u/o/2/m/c/o/X/d736r/H/AKn72+/H/V/2D+0v0v5L/F/bH3/yv9H+r/8AI/8A13/l/wDXH7n/AB39j9f/AE7/AIb+w/8A447z3g+/7y+wH/tQ/wA/P/2Q==" class="h-full w-full rounded-full object-cover border-4 border-white" alt="Mohammad Eftu's Profile Picture">
                </div>
            </div>
            <h1 id="name-heading" class="text-4xl sm:text-5xl lg:text-7xl font-bold mb-2">
                <span class="text-white">Mohammad Abdur Rashid Eftu</span>
            </h1>
            <p class="text-xl sm:text-2xl font-semibold opacity-90">Cyber Security Expert</p>
        </header>

        <!-- About Me Section -->
        <section id="about" class="glass-card rounded-3xl p-8 sm:p-12 mb-24 animate-on-scroll">
            <h2 class="text-3xl sm:text-4xl font-bold mb-6 text-center">About Me</h2>
            <p class="text-lg leading-relaxed text-center max-w-3xl mx-auto opacity-90">
                With a passion for protecting digital assets and a relentless drive to stay ahead of threats, I specialize in
                identifying vulnerabilities, implementing robust security protocols, and leading proactive defense strategies. My expertise
                spans across network security, penetration testing, and incident response, ensuring systems remain resilient in an ever-evolving
                threat landscape.
            </p>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="mb-24">
            <h2 class="text-3xl sm:text-4xl font-bold mb-10 text-center animate-on-scroll">My Expertise</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">🛡️</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Network Security</h3>
                    <p class="opacity-80 text-center">Securing networks and infrastructure against unauthorized access and cyber attacks.</p>
                </div>
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">🔍</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Penetration Testing</h3>
                    <p class="opacity-80 text-center">Simulating attacks to find and fix security vulnerabilities before they are exploited.</p>
                </div>
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">🔐</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Cryptography</h3>
                    <p class="opacity-80 text-center">Implementing and managing cryptographic protocols to protect data in transit and at rest.</p>
                </div>
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">🚨</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Incident Response</h3>
                    <p class="opacity-80 text-center">Developing and executing plans to respond to and recover from security breaches.</p>
                </div>
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">💻</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Ethical Hacking</h3>
                    <p class="opacity-80 text-center">Utilizing hacking techniques for defensive purposes to secure and fortify systems.</p>
                </div>
                <!-- Skill Card -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <div class="text-5xl mb-4 text-center">📘</div>
                    <h3 class="text-xl font-bold mb-2 text-center">Security Audits</h3>
                    <p class="opacity-80 text-center">Conducting comprehensive security audits to identify and mitigate risks.</p>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="mb-24">
            <h2 class="text-3xl sm:text-4xl font-bold mb-10 text-center animate-on-scroll">Featured Projects</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Project Card 1 -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <h3 class="text-xl font-bold mb-2 text-center">System Hardening Framework</h3>
                    <p class="opacity-80 text-center">A custom framework designed to streamline the process of securing operating systems and applications.</p>
                </div>
                <!-- Project Card 2 -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <h3 class="text-xl font-bold mb-2 text-center">Threat Intelligence Dashboard</h3>
                    <p class="opacity-80 text-center">Developed a dashboard to visualize and track real-time threat data from various sources.</p>
                </div>
                <!-- Project Card 3 -->
                <div class="glass-card rounded-2xl p-6 animate-on-scroll">
                    <h3 class="text-xl font-bold mb-2 text-center">Secure Authentication System</h3>
                    <p class="opacity-80 text-center">Built a multi-factor authentication system with robust password hashing and session management.</p>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="glass-card rounded-3xl p-8 sm:p-12 animate-on-scroll">
            <h2 class="text-3xl sm:text-4xl font-bold mb-6 text-center">Get In Touch</h2>
            <p class="text-lg leading-relaxed text-center max-w-3xl mx-auto opacity-90">
                I am always open to new opportunities and collaborations. Feel free to connect with me.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center mt-8 space-y-4 sm:space-y-0 sm:space-x-8">
                <a href="mailto:arabdurrashid779@gmail.com" class="bg-white/20 backdrop-blur-md text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:scale-110 shadow-lg">Email</a>
                <a href="https://www.linkedin.com/in/abdur-rashid-73328a57" class="bg-white/20 backdrop-blur-md text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:scale-110 shadow-lg">LinkedIn</a>
                <a href="https://github.com/Eftu779" class="bg-white/20 backdrop-blur-md text-white font-bold py-3 px-6 rounded-full transition-all duration-300 hover:scale-110 shadow-lg">GitHub</a>
            </div>
        </section>

    </div>

    <!-- Scroll to Top Button -->
    <button id="scrollToTopBtn" class="scroll-to-top">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 10l7-7m0 0l7 7m-7-7v18" />
        </svg>
    </button>

    <script>
        // Scroll to top button functionality
        const scrollToTopBtn = document.getElementById('scrollToTopBtn');
        window.onscroll = function() {
            if (document.body.scrollTop > 200 || document.documentElement.scrollTop > 200) {
                scrollToTopBtn.classList.add('show');
            } else {
                scrollToTopBtn.classList.remove('show');
            }
        };

        scrollToTopBtn.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Scroll animation functionality
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('is-visible');
                    observer.unobserve(entry.target); // Unobserve after it becomes visible
                }
            });
        }, {
            threshold: 0.1
        });

        document.querySelectorAll('.animate-on-scroll').forEach(section => {
            observer.observe(section);
        });
    </script>
</body>
</html>
