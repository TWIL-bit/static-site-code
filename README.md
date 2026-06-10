<! DOCTYPE html>


    <html lang="en">


    <head>
        <meta charset="UTF-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Resume</title>
        <link rel="stylesheet" href="style2.css">
    </head>


    <body>
		<h1>Welcome</h1>
        <p>You are visitor number:</p>
        <div id="visitorCount">Loading...</div>

        <script>
            const functionUrl = "https://visitor-counter-func-c7gehyfscdf6a0fq.canadacentral-01.azurewebsites.net/api/VisitorCounter?code=";

            fetch(functionUrl)
                .then(response => response.text()) // 👈 read response as plain text
                .then(raw => {
                    console.log("Raw response:", raw);
                    const countEl = document.getElementById("visitorCount");
                    countEl.textContent = raw;
                })
                .catch(error => {
                    console.error("Fetch error:", error);
                    const countEl = document.getElementById("visitorCount");
                    if (countEl) countEl.textContent = "Unavailable";
                });
        </script>

		


        <div class="container">
            <div class="profile">
                <div class="profile_container">
                    <div>
                        <h1 class="profile_name">
                            <span class="profile_name_firstName">Terry</span>
                            <span class="profile_name_lastName">Wilson Jr</span>
                        </h1>
                        <p class="profile_title">Accountant</p>
                        <p class="description">
                            IT / Cybersecurity Professional with a Security Clearance, CompTIA Security+, and Microsoft Azure 
                            certification. Experience in building hands-on labs, including Active Directory, SOAR/EDR automation, 
                            networking and cloud deployment. Brings 4+ years of professional experience in compliance, data 
                            integrity, and process accuracy with proven ability to translate technical knowledge into business 
                            solutions. 
                        </p>
                        <a class="download" href="./ITResume5.pdf" download="Resume.pdf">Download</a>
                    </div>
                </div>
            </div>
            <div class="group-1">
                <div class="skills">
                    <h3 class="title">Skills</h3>
                    <ul class="skill_list description">
                        <li> Linux </li>
                        <li> Python </li>
                        <li> Wireshark </li>
                        <li> Splunk </li>
                        <li> Active Directrory </li>
                    </ul>
                </div>
                <div class="edu">
                    <h3 class="title">Education</h3>
                    <div class="edu_item">
                        <p class="item_preTitle">2018-2022</p>
                        <h4 class="item_title">BS in Accounting</h4>
                        <p class="item_subtitle">Alabama A&M University</p>
                    </div>
                </div>

            </div>
            <div class="group-2">
                <div class="certification">
                    <h3 class="title">Certification</h3>
                    <div class="certification_item">
                        <p class="item_preTitle">2025</p>
                        <h4 class="item_title">CompTIA Security+</h4>
                    </div>
                    <div>
                        <p class="item_preTitle">2025</p>
                        <h4 class="item_title">Microsoft Azure AZ-900</h4>
                    </div>
                </div>
                <div class="exp">
                    <h3 class="title">Experience</h3>
                    <div class="exp_item">
                        <p class="item_preTitle">2021 - 2025</p>
                        <h4 class="item_title">US ARMY SPACE & MISSILE DEFENSE COMMAND</h4>
                        <p class="item_subtitle">Accountant</p>
                    </div>
                </div>
            </div>
            <hr>
            <div class="group-3">
                <div class="contact">
                    <h3 class="title">Contact</h3>
                    <div class="contact_info">
                        <p class="description">
                            Madison, Alabama
                        </p>
                        <p class="description">
                            wilson13.twj@gmail.com
                        </p>
                        <p class="description">
                            334-507-2560
                        </p>
                    </div>
                </div>
                <div class="socials">
                    <h3 class="title">Socials</h3>
                    <div class="social_items">
                        <a class="social_item" href="https://www.linkedin.com/in/terry-wilson-jr-30ab6616a">
                            www.linkedin.com/in/terry-wilson-jr-30ab6616a
                        </a>
						<a class="social_item" href="https://github.com/TWIL-bit">
                            github.com/TWIL-bit
                        </a>
                    </div>
                </div>

            </div>
        </div>
    </body>


    </html>
