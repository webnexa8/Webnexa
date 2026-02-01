<!DOCTYPE html>
<html lang="en">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Webnexa8 | Panter's Special Birthday & Social Growth</title>
    <meta name="description" content="Celebrate Panter's special birthday with Webnexa8. Expert social media growth services to grow your followers, likes, comments, views, and shares.">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Dancing+Script:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: "#FF6B8B",
                        secondary: "#4ECDC4",
                        accent: "#FFD166",
                        dark: "#1A1C2C",
                        light: "#F7F9FC"
                    },
                    fontFamily: {
                        'poppins': ['Poppins', 'sans-serif'],
                        'dancing': ['Dancing Script', 'cursive']
                    }
                }
            }
        }
    </script>
    <style>
        .gradient-bg { background: linear-gradient(135deg, #FF6B8B 0%, #FFD166 50%, #4ECDC4 100%); }
        .card-hover:hover { transform: translateY(-5px); transition: all 0.3s ease; box-shadow: 0 20px 40px rgba(0,0,0,0.1); }
        .social-growth-card { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
        #qrcode img { margin: 0 auto; border: 8px solid white; border-radius: 10px; }
        .service-modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background-color: rgba(0,0,0,0.7); z-index: 1000; }
        .service-modal.active { display: flex; }
        .logo-img { max-height: 50px; max-width: 180px; object-fit: contain; }
        .modal-content { max-width: 500px; width: 90%; max-height: 90vh; overflow-y: auto; }
    </style>
</head>
<body class="min-h-screen bg-light font-poppins">
    <!-- Service Modals -->
    <div id="followersModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-bold text-dark">Grow Followers</h3>
                <button onclick="closeModal('followersModal')" class="text-gray-500 hover:text-dark text-2xl">&times;</button>
            </div>
            <form id="followersForm" class="space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="text" placeholder="Account Username (e.g., @username)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="url" placeholder="Account Link (Instagram profile URL)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="number" placeholder="How many followers do you want?" min="100" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <textarea placeholder="Additional notes or requirements..." class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" rows="3"></textarea>
                <button type="submit" class="w-full bg-gradient-to-r from-purple-500 to-pink-600 text-white py-4 rounded-xl font-bold hover:opacity-90 transition">Get Followers Quote</button>
            </form>
        </div>
    </div>

    <div id="likesModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-bold text-dark">Get More Likes</h3>
                <button onclick="closeModal('likesModal')" class="text-gray-500 hover:text-dark text-2xl">&times;</button>
            </div>
            <form id="likesForm" class="space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="text" placeholder="Account Username (e.g., @username)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="url" placeholder="Post/Account Link" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="number" placeholder="How many likes do you want?" min="100" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <textarea placeholder="Specific post links or requirements..." class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" rows="3"></textarea>
                <button type="submit" class="w-full bg-gradient-to-r from-green-500 to-blue-600 text-white py-4 rounded-xl font-bold hover:opacity-90 transition">Get Likes Quote</button>
            </form>
        </div>
    </div>

    <div id="commentsModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-bold text-dark">Boost Comments</h3>
                <button onclick="closeModal('commentsModal')" class="text-gray-500 hover:text-dark text-2xl">&times;</button>
            </div>
            <form id="commentsForm" class="space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="text" placeholder="Account Username (e.g., @username)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="url" placeholder="Post/Account Link" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="number" placeholder="How many comments do you want?" min="50" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <textarea placeholder="Type of comments or specific requirements..." class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" rows="3"></textarea>
                <button type="submit" class="w-full bg-gradient-to-r from-yellow-500 to-orange-600 text-white py-4 rounded-xl font-bold hover:opacity-90 transition">Get Comments Quote</button>
            </form>
        </div>
    </div>

    <div id="viewsModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-bold text-dark">Increase Views</h3>
                <button onclick="closeModal('viewsModal')" class="text-gray-500 hover:text-dark text-2xl">&times;</button>
            </div>
            <form id="viewsForm" class="space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="text" placeholder="Account Username (e.g., @username)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="url" placeholder="Video/Reel Link" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="number" placeholder="How many views do you want?" min="1000" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <div>
                    <label class="block text-gray-700 mb-2">Type of Content:</label>
                    <select class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary">
                        <option>Instagram Reels</option>
                        <option>Instagram Videos</option>
                        <option>YouTube Videos</option>
                        <option>TikTok Videos</option>
                        <option>Other</option>
                    </select>
                </div>
                <button type="submit" class="w-full bg-gradient-to-r from-pink-500 to-purple-600 text-white py-4 rounded-xl font-bold hover:opacity-90 transition">Get Views Quote</button>
            </form>
        </div>
    </div>

    <div id="sharesModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4">
            <div class="flex justify-between items-center mb-6">
                <h3 class="text-2xl font-bold text-dark">Amplify Shares</h3>
                <button onclick="closeModal('sharesModal')" class="text-gray-500 hover:text-dark text-2xl">&times;</button>
            </div>
            <form id="sharesForm" class="space-y-4">
                <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="text" placeholder="Account Username (e.g., @username)" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="url" placeholder="Post/Content Link" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <input type="number" placeholder="How many shares do you want?" min="100" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                <textarea placeholder="Platforms or specific requirements..." class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" rows="3"></textarea>
                <button type="submit" class="w-full bg-gradient-to-r from-red-500 to-orange-600 text-white py-4 rounded-xl font-bold hover:opacity-90 transition">Get Shares Quote</button>
            </form>
        </div>
    </div>

    <!-- Thank You Modal -->
    <div id="thankYouModal" class="service-modal items-center justify-center">
        <div class="modal-content bg-white rounded-3xl p-8 m-4 text-center">
            <div class="text-6xl text-green-500 mb-4">
                <i class="fas fa-check-circle"></i>
            </div>
            <h3 class="text-2xl font-bold text-dark mb-4">Thank You!</h3>
            <p class="text-gray-600 mb-6">We have received your request and will contact you within 24 hours with a quote.</p>
            <p class="text-gray-600 mb-6">All information has been sent to <span class="font-bold text-primary">Webnexa8@gmail.com</span></p>
            <button onclick="closeModal('thankYouModal')" class="w-full bg-dark text-white py-4 rounded-xl font-bold hover:bg-primary transition">Close</button>
        </div>
    </div>

    <!-- Main Content -->
    <header class="gradient-bg text-white sticky top-0 z-50 shadow-lg">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <!-- Webnexa8 Logo - Replace with your actual logo -->
                <div class="flex items-center space-x-3">
                    <div class="bg-white p-2 rounded-lg">
                        <!-- Replace this with your actual logo image -->
                        <div class="flex items-center space-x-2">
                            <i class="fas fa-rocket text-primary text-2xl"></i>
                            <span class="text-dark font-bold text-xl">WEBNEXA8</span>
                        </div>
                        <!-- If you have logo image: <img src="your-logo.png" alt="Webnexa8" class="logo-img"> -->
                    </div>
                    <div class="hidden md:block">
                        <p class="text-sm italic">SLOGAN HERE</p>
                    </div>
                </div>
            </div>
            <div class="hidden md:flex space-x-8 font-medium">
                <a href="#social-growth" class="hover:text-dark transition">Social Growth</a>
                <a href="#instagram-qr" class="hover:text-dark transition">Connect</a>
                <a href="#registration" class="hover:text-dark transition">RSVP</a>
            </div>
            <a href="https://www.instagram.com/webnexa8?igsh=OGJrMXd2N2Jhb2ll" target="_blank" class="bg-dark text-white px-6 py-2 rounded-full text-sm font-semibold hover:bg-white hover:text-dark transition">
                Follow @Webnexa8
            </a>
        </nav>
    </header>

    <section class="py-20 text-center bg-white px-4">
        <h2 class="text-5xl font-bold text-dark mb-4">Panter's Birthday <span class="text-primary font-dancing">&</span> Social Growth</h2>
        <p class="text-xl text-gray-600 max-w-2xl mx-auto mb-10">Celebrate with us and skyrocket your digital presence. Powered by Webnexa8.</p>
        <div class="flex justify-center gap-4">
            <a href="#registration" class="bg-primary text-white px-8 py-3 rounded-full font-bold shadow-lg hover:scale-105 transition">Register for Event</a>
            <a href="#social-growth" class="bg-secondary text-white px-8 py-3 rounded-full font-bold shadow-lg hover:scale-105 transition">Grow My Account</a>
        </div>
    </section>

    <section id="social-growth" class="py-16 bg-dark text-white">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-2">Grow Your Social Media Presence</h2>
            <p class="text-gray-400 mb-12">Expert services tailored for maximum engagement</p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-6">
                <div class="social-growth-card p-8 rounded-2xl card-hover cursor-pointer" onclick="openModal('followersModal')">
                    <i class="fas fa-users text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">Followers</h3>
                    <p class="text-sm opacity-80">Organic and targeted growth for your profile.</p>
                    <button class="mt-4 text-sm font-semibold bg-white text-purple-600 px-4 py-2 rounded-full hover:bg-purple-50 transition">Get Followers</button>
                </div>
                <div class="bg-gradient-to-r from-green-400 to-blue-500 p-8 rounded-2xl card-hover cursor-pointer" onclick="openModal('likesModal')">
                    <i class="fas fa-heart text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">Likes</h3>
                    <p class="text-sm opacity-80">Boost your likes and engagement rate.</p>
                    <button class="mt-4 text-sm font-semibold bg-white text-green-600 px-4 py-2 rounded-full hover:bg-green-50 transition">Get Likes</button>
                </div>
                <div class="bg-gradient-to-r from-yellow-400 to-orange-500 p-8 rounded-2xl card-hover cursor-pointer" onclick="openModal('commentsModal')">
                    <i class="fas fa-comment text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">Comments</h3>
                    <p class="text-sm opacity-80">Increase meaningful comments on posts.</p>
                    <button class="mt-4 text-sm font-semibold bg-white text-orange-600 px-4 py-2 rounded-full hover:bg-orange-50 transition">Get Comments</button>
                </div>
                <div class="bg-gradient-to-r from-purple-400 to-pink-500 p-8 rounded-2xl card-hover cursor-pointer" onclick="openModal('viewsModal')">
                    <i class="fas fa-eye text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">Views</h3>
                    <p class="text-sm opacity-80">Viral-ready views for Reels, Videos, and Stories.</p>
                    <button class="mt-4 text-sm font-semibold bg-white text-pink-600 px-4 py-2 rounded-full hover:bg-pink-50 transition">Get Views</button>
                </div>
                <div class="bg-gradient-to-r from-red-400 to-orange-500 p-8 rounded-2xl card-hover cursor-pointer" onclick="openModal('sharesModal')">
                    <i class="fas fa-share-alt text-4xl mb-4"></i>
                    <h3 class="text-xl font-bold mb-2">Shares</h3>
                    <p class="text-sm opacity-80">Amplify your reach across all platforms.</p>
                    <button class="mt-4 text-sm font-semibold bg-white text-red-600 px-4 py-2 rounded-full hover:bg-red-50 transition">Get Shares</button>
                </div>
            </div>
        </div>
    </section>

    <section id="instagram-qr" class="py-16 bg-light">
        <div class="container mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold text-dark mb-4">Connect with Webnexa8</h2>
            <p class="text-gray-600 mb-8">Scan the QR code to visit our official Instagram</p>
            <div class="inline-block p-6 bg-white rounded-3xl shadow-xl">
                <div id="qrcode"></div>
                <p class="mt-4 font-bold text-primary">@webnexa8</p>
            </div>
        </div>
    </section>

    <section id="registration" class="py-16 bg-white">
        <div class="container mx-auto px-4 max-w-lg">
            <div class="bg-light p-8 rounded-3xl shadow-inner border border-gray-100">
                <h2 class="text-3xl font-bold text-center mb-8">Event RSVP</h2>
                <form id="rsvpForm" class="space-y-4">
                    <input type="text" placeholder="Your Name" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                    <input type="email" placeholder="Your Email" class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                    <select class="w-full p-4 rounded-xl border outline-none focus:ring-2 focus:ring-primary" required>
                        <option value="">Number of Guests</option>
                        <option>1</option>
                        <option>2</option>
                        <option>3+</option>
                    </select>
                    <button type="submit" class="w-full bg-dark text-white py-4 rounded-xl font-bold hover:bg-primary transition">Confirm Attendance</button>
                </form>
            </div>
        </div>
    </section>

    <footer class="bg-dark text-white py-12 border-t border-gray-800">
        <div class="container mx-auto px-4 text-center">
            <!-- Webnexa8 Logo in Footer -->
            <div class="flex justify-center mb-6">
                <div class="bg-white p-3 rounded-lg">
                    <div class="flex items-center space-x-2">
                        <i class="fas fa-rocket text-primary text-2xl"></i>
                        <span class="text-dark font-bold text-xl">WEBNEXA8</span>
                    </div>
                </div>
            </div>
            <div class="flex flex-col items-center space-y-4">
                <div class="flex items-center space-x-3">
                    <i class="fas fa-envelope text-primary"></i>
                    <a href="mailto:Webnexa8@gmail.com" class="hover:text-primary transition">Webnexa8@gmail.com</a>
                </div>
                <div class="flex space-x-6 py-4">
                    <a href="https://www.instagram.com/webnexa8?igsh=OGJrMXd2N2Jhb2ll" class="text-2xl hover:text-primary"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="text-2xl hover:text-primary"><i class="fab fa-facebook"></i></a>
                    <a href="#" class="text-2xl hover:text-primary"><i class="fab fa-whatsapp"></i></a>
                </div>
                <p class="text-gray-500 text-sm">&copy; 2024 Webnexa8. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Generate QR Code for Instagram
        new QRCode(document.getElementById("qrcode"), {
            text: "https://www.instagram.com/webnexa8?igsh=OGJrMXd2N2Jhb2ll",
            width: 200,
            height: 200,
            colorDark : "#1A1C2C",
            colorLight : "#ffffff",
            correctLevel : QRCode.CorrectLevel.H
        });

        // Modal Functions
        function openModal(modalId) {
            document.getElementById(modalId).classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('active');
            document.body.style.overflow = 'auto';
        }

        // Close modal when clicking outside
        document.querySelectorAll('.service-modal').forEach(modal => {
            modal.addEventListener('click', function(e) {
                if (e.target === this) {
                    this.classList.remove('active');
                    document.body.style.overflow = 'auto';
                }
            });
        });

        // Form Submission Functions
        function submitServiceForm(serviceType, formId) {
            const form = document.getElementById(formId);
            const formData = new FormData(form);
            const data = Object.fromEntries(formData.entries());
            
            // Add service type to data
            data.serviceType = serviceType;
            
            // Send email (simulated)
            sendEmailToWebnexa8(data);
            
            // Reset form
            form.reset();
            
            // Show thank you modal
            closeModal(formId.replace('Form', 'Modal'));
            setTimeout(() => openModal('thankYouModal'), 300);
            
            return false;
        }

        function sendEmailToWebnexa8(data) {
            // Format email content
            const emailContent = `
                NEW SERVICE REQUEST - ${data.serviceType.toUpperCase()}
                
                Client Information:
                - Name: ${data.name || 'Not provided'}
                - Username: ${data.username || 'Not provided'}
                - Account Link: ${data.link || 'Not provided'}
                - Quantity: ${data.quantity || 'Not provided'}
                - Service: ${data.serviceType}
                - Additional Notes: ${data.notes || 'None'}
                - Timestamp: ${new Date().toLocaleString()}
                
                Please respond within 24 hours.
            `;
            
            // In production, use EmailJS or backend service
            // For now, we'll log it and simulate email sending
            console.log("Email to be sent to Webnexa8@gmail.com:");
            console.log(emailContent);
            
            // You can use EmailJS to actually send the email
            // emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", {
            //     to_email: "webnexa8@gmail.com",
            //     subject: `New ${data.serviceType} Request from ${data.name}`,
            //     message: emailContent
            // });
            
            // Create a mailto link as fallback
            const subject = `New ${data.serviceType} Request from ${data.name}`;
            const body = encodeURIComponent(emailContent);
            window.location.href = `mailto:webnexa8@gmail.com?subject=${encodeURIComponent(subject)}&body=${body}`;
        }

        // Attach form submit handlers
        document.getElementById('followersForm').addEventListener('submit', (e) => {
            e.preventDefault();
            submitServiceForm('Followers', 'followersForm');
        });

        document.getElementById('likesForm').addEventListener('submit', (e) => {
            e.preventDefault();
            submitServiceForm('Likes', 'likesForm');
        });

        document.getElementById('commentsForm').addEventListener('submit', (e) => {
            e.preventDefault();
            submitServiceForm('Comments', 'commentsForm');
        });

        document.getElementById('viewsForm').addEventListener('submit', (e) => {
            e.preventDefault();
            submitServiceForm('Views', 'viewsForm');
        });

        document.getElementById('sharesForm').addEventListener('submit', (e) => {
            e.preventDefault();
            submitServiceForm('Shares', 'sharesForm');
        });

        // RSVP Form
        document.getElementById('rsvpForm').addEventListener('submit', (e) => {
            e.preventDefault();
            const formData = new FormData(e.target);
            const data = Object.fromEntries(formData.entries());
            
            // Send RSVP email
            const rsvpContent = `
                NEW EVENT RSVP
                
                Name: ${data.name}
                Email: ${data.email}
                Guests: ${data.guests}
                Event: Panter's Birthday & Social Growth
                Timestamp: ${new Date().toLocaleString()}
            `;
            
            const subject = `New RSVP for Panter's Birthday Event`;
            const body = encodeURIComponent(rsvpContent);
            window.location.href = `mailto:webnexa8@gmail.com?subject=${encodeURIComponent(subject)}&body=${body}`;
            
            alert('Thank you for your RSVP! We have sent your information to Webnexa8.');
            e.target.reset();
        });
    </script>
</body>
</html>
