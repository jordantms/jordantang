[Minimalist.Digital.Business.Card (1).html](https://github.com/user-attachments/files/36279761/Minimalist.Digital.Business.Card.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jordan Tang</title>
    <meta name="description" content="Jordan Tang — Orange Coast College | Computer Science">

    <!-- Classic Old-Style Serif Typography matching the reference aesthetic -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* =====================================================================
           PURE SERIF DIGITAL BUSINESS CARD STYLING
        ====================================================================== */
        :root {
            --bg-paper: #fcfcfb;
            --ink-primary: #111111;
            --ink-secondary: #2b2b2b;
        }

        * {
            box-sizing: border-box;
        }

        html, body {
            height: 100%;
            margin: 0;
            padding: 0;
            background-color: var(--bg-paper);
            color: var(--ink-primary);
            font-family: 'Cormorant Garamond', Georgia, 'Times New Roman', serif;
            /* Old-style proportional figures matching the screenshot's numerals */
            font-variant-numeric: oldstyle-nums proportional-nums;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }

        /* Small-caps centerpiece styling matching "FAUZAN RAHMAN" */
        .name-small-caps {
            font-variant-caps: small-caps;
            letter-spacing: 0.04em;
        }

        /* Subtle, unintrusive link hover behavior */
        .clean-link {
            color: inherit;
            text-decoration: none;
            transition: opacity 0.2s ease;
        }

        .clean-link:hover {
            opacity: 0.58;
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center px-6 py-12 selection:bg-neutral-900 selection:text-white">

    <!-- =====================================================================
         CENTERED TYPOGRAPHIC BUSINESS CARD CONTAINER
         Matches exact spatial ratios: Top Row -> Centerpiece -> Bottom Line
    ====================================================================== -->
    <main class="w-full max-w-[740px] flex flex-col justify-between min-h-[340px] sm:min-h-[380px]">

        <!-- =================================================================
             TOP ROW: PHONE NUMBER (LEFT) & UNIVERSITY / MAJOR (RIGHT)
        ================================================================== -->
        <header class="w-full flex flex-col sm:flex-row items-center sm:items-start justify-between gap-4 sm:gap-8 px-2 sm:px-8">
            <!-- Left Column: Phone Number -->
            <div class="text-[17px] sm:text-[18px] tracking-[0.02em] text-[#111111] pt-0.5">
                <a id="phone-link" href="tel:9513913668" class="clean-link">
                    <span id="phone-text">951 391 3668</span>
                </a>
            </div>

            <!-- Right Column: Institution & Program (Centered within its block) -->
            <div class="text-center leading-tight">
                <div id="school-name" class="text-[17px] sm:text-[18px] text-[#111111] tracking-[0.01em]">
                    Orange Coast College
                </div>
                <div id="school-sub" class="text-[11px] sm:text-[11.5px] text-[#2b2b2b] tracking-[0.01em] mt-0.5">
                    Computer Science
                </div>
            </div>
        </header>

        <!-- =================================================================
             CENTERPIECE: FULL NAME (LINKEDIN) & EMAIL (MAILTO)
        ================================================================== -->
        <section aria-label="Identity and Contact" class="my-14 sm:my-16 text-center">
            <h1 class="text-[32px] sm:text-[38px] font-medium leading-none text-[#111111]">
                <a
                    id="linkedin-link"
                    href="https://www.linkedin.com/in/jordantangg"
                    target="_blank"
                    rel="noopener noreferrer"
                    title="LinkedIn Profile"
                    class="clean-link name-small-caps"
                >
                    Jordan Tang
                </a>
            </h1>

            <p class="mt-1.5 text-[16px] sm:text-[17px] text-[#222222] tracking-[0.01em]">
                <a
                    id="email-link"
                    href="mailto:jordanthinhtang@gmail.com"
                    title="Send an email to Jordan Tang"
                    class="clean-link"
                >
                    jordanthinhtang@gmail.com
                </a>
            </p>
        </section>

        <!-- =================================================================
             BOTTOM LINE: LOCATIONS (WITH SPOTIFY LINK) & RESUME PDF
             Note: Drop your finished "resume.pdf" into the same GitHub folder
        ================================================================== -->
        <footer class="w-full text-center text-[12px] sm:text-[13px] text-[#222222] tracking-[0.01em]">
            <span>San Jacinto, CA / </span>
            <a
                id="spotify-link"
                href="https://open.spotify.com/user/eoerx5r2gcx4d9lqqnvqyvxnk"
                target="_blank"
                rel="noopener noreferrer"
                title="Spotify Profile"
                class="clean-link"
            >Ho Chi Minh City, Vietnam</a>
            <span class="mx-1.5 text-[#555555]">|</span>
            <a
                id="resume-link"
                href="./resume.pdf"
                target="_blank"
                rel="noopener noreferrer"
                title="View Resume (PDF)"
                class="clean-link font-bold text-[#111111]"
            >Resume</a>
        </footer>

    </main>

    <!-- =====================================================================
         QUICK CONFIG SCRIPT (EDIT PHONE NUMBER, GPA, OR RESUME PATH HERE)
    ====================================================================== -->
    <script>
        const CONFIG = {
            // Update your phone number whenever you're ready (or set to "" to leave blank)
            phoneDisplay: "951 391 3668",
            phoneHref: "tel:9513913668",

            // Education header (e.g., "Computer Science | GPA: 4.00/4.00")
            schoolName: "Orange Coast College",
            schoolDetail: "Computer Science",

            // Links
            fullName: "Jordan Tang",
            linkedinUrl: "https://www.linkedin.com/in/jordantangg",
            email: "jordanthinhtang@gmail.com",
            spotifyUrl: "https://open.spotify.com/user/eoerx5r2gcx4d9lqqnvqyvxnk",

            // Upload "resume.pdf" to the root of your GitHub Pages repo to activate this link
            resumePdfPath: "./resume.pdf"
        };

        (function applyConfig() {
            const phoneText = document.getElementById("phone-text");
            const phoneLink = document.getElementById("phone-link");
            if (CONFIG.phoneDisplay) {
                phoneText.textContent = CONFIG.phoneDisplay;
                phoneLink.href = CONFIG.phoneHref;
            } else {
                phoneLink.style.visibility = "hidden";
            }

            document.getElementById("school-name").textContent = CONFIG.schoolName;
            document.getElementById("school-sub").textContent = CONFIG.schoolDetail;

            const linkedinEl = document.getElementById("linkedin-link");
            linkedinEl.textContent = CONFIG.fullName;
            linkedinEl.href = CONFIG.linkedinUrl;

            const emailEl = document.getElementById("email-link");
            emailEl.textContent = CONFIG.email;
            emailEl.href = `mailto:${CONFIG.email}`;

            document.getElementById("spotify-link").href = CONFIG.spotifyUrl;
            document.getElementById("resume-link").href = CONFIG.resumePdfPath;
        })();
    </script>
</body>
</html>
