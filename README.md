<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Fashion Moodboard - Your Digital Stylist</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            animation: fadeInDown 0.8s ease;
        }

        h1 {
            font-size: 3em;
            font-weight: 700;
            margin-bottom: 10px;
            text-shadow: 2px 2px 20px rgba(0,0,0,0.2);
        }

        .tagline {
            font-size: 1.2em;
            opacity: 0.95;
            font-weight: 300;
        }

        .tabs {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-bottom: 30px;
        }

        .tab {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .tab:hover {
            background: rgba(255, 255, 255, 0.3);
        }

        .tab.active {
            background: white;
            color: #667eea;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            animation: fadeInUp 0.8s ease;
        }

        .style-quiz {
            grid-column: 1 / -1;
        }

        .question-group {
            margin-bottom: 25px;
        }

        .question-label {
            font-size: 1.1em;
            font-weight: 600;
            color: #2d3748;
            margin-bottom: 12px;
            display: block;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 10px;
        }

        .option {
            background: linear-gradient(135deg, #f5f7fa 0%, #e4e8ec 100%);
            border: 2px solid transparent;
            padding: 15px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            transform: translateY(-3px);
            border-color: #667eea;
        }

        .option.selected {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border-color: #764ba2;
        }

        .input-field {
            width: 100%;
            padding: 12px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 1em;
            transition: all 0.3s ease;
        }

        .input-field:focus {
            outline: none;
            border-color: #667eea;
        }

        .upload-area {
            border: 3px dashed #667eea;
            border-radius: 15px;
            padding: 50px 20px;
            margin: 20px 0;
            cursor: pointer;
            transition: all 0.3s ease;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.05), rgba(118, 75, 162, 0.05));
            text-align: center;
        }

        .upload-area:hover {
            border-color: #764ba2;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
            transform: translateY(-5px);
        }

        .upload-icon {
            font-size: 4em;
            margin-bottom: 15px;
        }

        input[type="file"] {
            display: none;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 30px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
            width: 100%;
            margin-top: 20px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.6);
        }

        .wardrobe-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 15px;
            margin-top: 20px;
            max-height: 400px;
            overflow-y: auto;
        }

        .wardrobe-item {
            position: relative;
            aspect-ratio: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }

        .wardrobe-item:hover {
            transform: scale(1.05);
        }

        .wardrobe-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .remove-btn {
            position: absolute;
            top: 5px;
            right: 5px;
            background: rgba(255, 255, 255, 0.9);
            border: none;
            border-radius: 50%;
            width: 25px;
            height: 25px;
            cursor: pointer;
            font-size: 0.9em;
            transition: all 0.3s ease;
        }

        .remove-btn:hover {
            background: #ff4757;
            color: white;
        }

        .results-section {
            grid-column: 1 / -1;
        }

        .outfit-suggestions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .outfit-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .outfit-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .outfit-image {
            width: 100%;
            height: 280px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
        }

        .outfit-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .outfit-content {
            padding: 20px;
        }

        .outfit-title {
            font-size: 1.3em;
            font-weight: 700;
            color: #667eea;
            margin-bottom: 10px;
        }

        .outfit-desc {
            color: #4a5568;
            line-height: 1.6;
            margin-bottom: 15px;
        }

        .outfit-items {
            background: rgba(255, 255, 255, 0.7);
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 15px;
            font-size: 0.95em;
            color: #2d3748;
        }

        .outfit-items strong {
            color: #667eea;
            display: block;
            margin-bottom: 5px;
        }

        .shopping-link {
            display: inline-block;
            background: #48bb78;
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            text-decoration: none;
            font-size: 0.9em;
            font-weight: 600;
            transition: all 0.3s ease;
            margin-top: 10px;
        }

        .shopping-link:hover {
            background: #38a169;
            transform: translateY(-2px);
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .tag {
            background: rgba(102, 126, 234, 0.2);
            color: #667eea;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            font-weight: 600;
        }

        .loading {
            display: none;
            text-align: center;
            padding: 40px;
        }

        .loading.active {
            display: block;
        }

        .spinner {
            border: 4px solid rgba(102, 126, 234, 0.2);
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h2 {
            color: #2d3748;
            margin-bottom: 15px;
            font-size: 1.8em;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 2em;
            }

            .tagline {
                font-size: 1em;
            }

            .tabs {
                flex-direction: column;
            }

            .tab {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>✨ AI Fashion Moodboard</h1>
            <p class="tagline">Your Personal Digital Stylist</p>
        </header>

        <div class="tabs">
            <button class="tab active" onclick="switchTab('style-profile')">🎨 Style Profile</button>
            <button class="tab" onclick="switchTab('wardrobe')">👗 Upload Wardrobe</button>
        </div>

        <!-- Style Profile Tab -->
        <div id="style-profile" class="tab-content active">
            <div class="card style-quiz">
                <h2>Tell Us Your Style</h2>
                <p style="color: #718096; margin-bottom: 25px;">Answer these quick questions to get personalized outfit recommendations!</p>

                <div class="question-group">
                    <label class="question-label">👤 What's your gender/style preference?</label>
                    <div class="options">
                        <div class="option" onclick="selectOption(this, 'gender', 'female')">Female</div>
                        <div class="option" onclick="selectOption(this, 'gender', 'male')">Male</div>
                        <div class="option" onclick="selectOption(this, 'gender', 'unisex')">Unisex</div>
                        <div class="option" onclick="selectOption(this, 'gender', 'any')">No Preference</div>
                    </div>
                </div>

                <div class="question-group">
                    <label class="question-label">🎯 What's your style vibe?</label>
                    <div class="options">
                        <div class="option" onclick="selectOption(this, 'vibe', 'casual')">Casual & Comfy</div>
                        <div class="option" onclick="selectOption(this, 'vibe', 'professional')">Professional</div>
                        <div class="option" onclick="selectOption(this, 'vibe', 'trendy')">Trendy & Bold</div>
                        <div class="option" onclick="selectOption(this, 'vibe', 'elegant')">Elegant & Classy</div>
                        <div class="option" onclick="selectOption(this, 'vibe', 'sporty')">Sporty & Active</div>
                        <div class="option" onclick="selectOption(this, 'vibe', 'bohemian')">Bohemian</div>
                    </div>
                </div>

                <div class="question-group">
                    <label class="question-label">🌈 Favorite colors?</label>
                    <div class="options">
                        <div class="option" onclick="selectOption(this, 'colors', 'neutrals')">Neutrals (Black, White, Beige)</div>
                        <div class="option" onclick="selectOption(this, 'colors', 'pastels')">Pastels</div>
                        <div class="option" onclick="selectOption(this, 'colors', 'bright')">Bright & Bold</div>
                        <div class="option" onclick="selectOption(this, 'colors', 'earth')">Earth Tones</div>
                        <div class="option" onclick="selectOption(this, 'colors', 'dark')">Dark Colors</div>
                    </div>
                </div>

                <div class="question-group">
                    <label class="question-label">📍 What occasion are you dressing for?</label>
                    <div class="options">
                        <div class="option" onclick="selectOption(this, 'occasion', 'everyday')">Everyday Wear</div>
                        <div class="option" onclick="selectOption(this, 'occasion', 'work')">Work/Office</div>
                        <div class="option" onclick="selectOption(this, 'occasion', 'date')">Date Night</div>
                        <div class="option" onclick="selectOption(this, 'occasion', 'party')">Party/Event</div>
                        <div class="option" onclick="selectOption(this, 'occasion', 'workout')">Workout</div>
                    </div>
                </div>

                <div class="question-group">
                    <label class="question-label">🌡️ What's the weather/season?</label>
                    <div class="options">
                        <div class="option" onclick="selectOption(this, 'season', 'spring')">Spring</div>
                        <div class="option" onclick="selectOption(this, 'season', 'summer')">Summer</div>
                        <div class="option" onclick="selectOption(this, 'season', 'fall')">Fall</div>
                        <div class="option" onclick="selectOption(this, 'season', 'winter')">Winter</div>
                    </div>
                </div>

                <div class="question-group">
                    <label class="question-label">💰 Budget range for shopping?</label>
                    <input type="text" class="input-field" id="budget" placeholder="e.g., $50-$200 or Low/Medium/High">
                </div>

                <button class="btn" onclick="generateStyleRecommendations()">Get My Style Recommendations ✨</button>
            </div>
        </div>

        <!-- Wardrobe Upload Tab -->
        <div id="wardrobe" class="tab-content">
            <div class="main-content">
                <div class="card">
                    <h2>📸 Upload Your Wardrobe</h2>
                    <div class="upload-area" onclick="document.getElementById('fileInput').click()">
                        <div class="upload-icon">👗</div>
                        <p><strong>Click to upload</strong></p>
                        <p style="margin-top: 10px; color: #718096; font-size: 0.9em;">
                            Add photos of your clothing items
                        </p>
                    </div>
                    <input type="file" id="fileInput" accept="image/*" multiple>
                    <button class="btn" onclick="generateWardrobeOutfits()">Match My Wardrobe ✨</button>
                </div>

                <div class="card">
                    <h2>👔 Your Wardrobe</h2>
                    <div class="wardrobe-grid" id="wardrobeGrid">
                        <div style="grid-column: 1/-1; text-align: center; padding: 40px; color: #a0aec0;">
                            No items yet. Upload your clothing!
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Results Section -->
        <div class="card results-section">
            <h2>✨ Your Personalized Outfit Recommendations</h2>
            <div class="loading" id="loading">
                <div class="spinner"></div>
                <p style="color: #667eea; font-weight: 600;">AI is crafting your perfect outfits...</p>
            </div>
            <div class="outfit-suggestions" id="outfitSuggestions">
                <div style="text-align: center; padding: 40px; color: #a0aec0;">
                    Complete your style profile or upload wardrobe items to get personalized recommendations!
                </div>
            </div>
        </div>
    </div>

    <script>
        let wardrobeItems = [];
        let styleProfile = {
            gender: '',
            vibe: '',
            colors: '',
            occasion: '',
            season: '',
            budget: ''
        };

        function switchTab(tabName) {
            document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
            
            event.target.classList.add('active');
            document.getElementById(tabName).classList.add('active');
        }

        function selectOption(element, category, value) {
            const parent = element.parentElement;
            parent.querySelectorAll('.option').forEach(opt => opt.classList.remove('selected'));
            element.classList.add('selected');
            styleProfile[category] = value;
        }

        document.getElementById('fileInput').addEventListener('change', function(e) {
            const files = Array.from(e.target.files);
            const grid = document.getElementById('wardrobeGrid');
            
            if (wardrobeItems.length === 0) {
                grid.innerHTML = '';
            }

            files.forEach(file => {
                const reader = new FileReader();
                reader.onload = function(event) {
                    const item = {
                        id: Date.now() + Math.random(),
                        src: event.target.result,
                        name: file.name
                    };
                    wardrobeItems.push(item);
                    
                    const itemDiv = document.createElement('div');
                    itemDiv.className = 'wardrobe-item';
                    itemDiv.innerHTML = `
                        <img src="${item.src}" alt="${item.name}">
                        <button class="remove-btn" onclick="removeItem(${item.id})">×</button>
                    `;
                    grid.appendChild(itemDiv);
                };
                reader.readAsDataURL(file);
            });
        });

        function removeItem(id) {
            wardrobeItems = wardrobeItems.filter(item => item.id !== id);
            const grid = document.getElementById('wardrobeGrid');
            grid.innerHTML = '';
            
            if (wardrobeItems.length === 0) {
                grid.innerHTML = '<div style="grid-column: 1/-1; text-align: center; padding: 40px; color: #a0aec0;">No items yet. Upload your clothing!</div>';
            } else {
                wardrobeItems.forEach(item => {
                    const itemDiv = document.createElement('div');
                    itemDiv.className = 'wardrobe-item';
                    itemDiv.innerHTML = `
                        <img src="${item.src}" alt="${item.name}">
                        <button class="remove-btn" onclick="removeItem(${item.id})">×</button>
                    `;
                    grid.appendChild(itemDiv);
                });
            }
        }

        async function generateStyleRecommendations() {
            styleProfile.budget = document.getElementById('budget').value;

            if (!styleProfile.gender || !styleProfile.vibe || !styleProfile.colors || 
                !styleProfile.occasion || !styleProfile.season) {
                alert('Please answer all questions to get personalized recommendations!');
                return;
            }

            const loading = document.getElementById('loading');
            const suggestions = document.getElementById('outfitSuggestions');
            
            loading.classList.add('active');
            suggestions.innerHTML = '';

            await new Promise(resolve => setTimeout(resolve, 2000));

            loading.classList.remove('active');

            const outfits = generateOutfitsFromProfile();
            displayOutfits(outfits);
        }

        async function generateWardrobeOutfits() {
            if (wardrobeItems.length === 0) {
                alert('Please upload at least one clothing item first!');
                return;
            }

            const loading = document.getElementById('loading');
            const suggestions = document.getElementById('outfitSuggestions');
            
            loading.classList.add('active');
            suggestions.innerHTML = '';

            await new Promise(resolve => setTimeout(resolve, 2000));

            loading.classList.remove('active');

            const outfits = generateOutfitsFromWardrobe();
            displayOutfits(outfits);
        }

        function generateOutfitsFromProfile() {
            const vibeStyles = {
                casual: [
                    { 
                        title: 'Relaxed Weekend Look', 
                        items: 'Denim jeans + Cozy sweater + White sneakers', 
                        desc: 'Perfect for running errands or coffee with friends',
                        image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Casual Chic', 
                        items: 'Joggers + Graphic tee + Denim jacket', 
                        desc: 'Comfortable yet stylish for everyday activities',
                        image: 'https://images.unsplash.com/photo-1434389677669-e08b4cac3105?w=500&h=700&fit=crop'
                    }
                ],
                professional: [
                    { 
                        title: 'Power Professional', 
                        items: 'Tailored blazer + Dress pants + Leather loafers', 
                        desc: 'Make a strong impression in the office',
                        image: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Smart Business Casual', 
                        items: 'Button-up shirt + Chinos + Oxford shoes', 
                        desc: 'Professional yet approachable',
                        image: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=500&h=700&fit=crop'
                    }
                ],
                trendy: [
                    { 
                        title: 'Street Style Edge', 
                        items: 'Oversized hoodie + Leather pants + Chunky boots', 
                        desc: 'On-trend and Instagram-ready',
                        image: 'https://images.unsplash.com/photo-1529139574466-a303027c1d8b?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Fashion Forward', 
                        items: 'Statement blazer + Wide-leg pants + Platform sneakers', 
                        desc: 'Bold choices that turn heads',
                        image: 'https://images.unsplash.com/photo-1483985988355-763728e1935b?w=500&h=700&fit=crop'
                    }
                ],
                elegant: [
                    { 
                        title: 'Timeless Elegance', 
                        items: 'Silk blouse + Midi skirt + Pointed heels', 
                        desc: 'Sophisticated and refined',
                        image: 'https://images.unsplash.com/photo-1487222477894-8943e31ef7b2?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Classic Grace', 
                        items: 'Tailored dress + Pearl accessories + Pumps', 
                        desc: 'Eternally chic',
                        image: 'https://images.unsplash.com/photo-1496747611176-843222e1e57c?w=500&h=700&fit=crop'
                    }
                ],
                sporty: [
                    { 
                        title: 'Athletic Athleisure', 
                        items: 'Performance leggings + Sports bra + Running shoes', 
                        desc: 'Gym to street style',
                        image: 'https://images.unsplash.com/photo-1518611012118-696072aa579a?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Active Comfort', 
                        items: 'Track pants + Athletic tank + Training shoes', 
                        desc: 'Ready for any workout',
                        image: 'https://images.unsplash.com/photo-1552196563-55cd4e45efb3?w=500&h=700&fit=crop'
                    }
                ],
                bohemian: [
                    { 
                        title: 'Boho Chic', 
                        items: 'Flowy maxi dress + Fringe vest + Sandals', 
                        desc: 'Free-spirited and relaxed',
                        image: 'https://images.unsplash.com/photo-1490481651871-ab68de25d43d?w=500&h=700&fit=crop'
                    },
                    { 
                        title: 'Festival Ready', 
                        items: 'Wide-leg pants + Crochet top + Statement jewelry', 
                        desc: 'Artistic and unique',
                        image: 'https://images.unsplash.com/photo-1509631179647-0177331693ae?w=500&h=700&fit=crop'
                    }
                ]
            };

            const selectedOutfits = vibeStyles[styleProfile.vibe] || vibeStyles.casual;
            
            return selectedOutfits.map((outfit, i) => ({
                ...outfit,
                tags: [styleProfile.vibe, styleProfile.season, styleProfile.occasion, styleProfile.colors],
                shopping: `Search: ${outfit.items.split('+')[0].trim()}`
            }));
        }

        function generateOutfitsFromWardrobe() {
            return [
                {
                    title: '🌸 Mix & Match Magic',
                    items: 'Your items can be combined in creative ways!',
                    desc: 'Layer your lighter pieces for a fresh spring look. Try pairing contrasting textures.',
                    tags: ['Wardrobe', 'Mix & Match', 'Creative'],
                    shopping: 'Add: Statement belt or scarf',
                    image: 'https://images.unsplash.com/photo-1469334031218-e382a71b716b?w=500&h=700&fit=crop'
                },
                {
                    title: '💼 Professional Power',
                    items: 'Smart combinations from your wardrobe',
                    desc: 'Your structured pieces work perfectly together. Add minimal accessories.',
                    tags: ['Professional', 'Polished', 'Wardrobe'],
                    shopping: 'Add: Classic watch or leather bag',
                    image: 'https://images.unsplash.com/photo-1487222477894-8943e31ef7b2?w=500&h=700&fit=crop'
                },
                {
                    title: '✨ Evening Elegance',
                    items: 'Dress up your wardrobe pieces',
                    desc: 'Elevate your basics with the right combinations and accessories.',
                    tags: ['Evening', 'Elegant', 'Wardrobe'],
                    shopping: 'Add: Statement jewelry or heels',
                    image: 'https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?w=500&h=700&fit=crop'
                }
            ];
        }

        function displayOutfits(outfits) {
            const suggestions = document.getElementById('outfitSuggestions');
            suggestions.innerHTML = '';

            outfits.forEach(outfit => {
                const card = document.createElement('div');
                card.className = 'outfit-card';
                card.innerHTML = `
                    <div class="outfit-image">
                        <img src="${outfit.image}" alt="${outfit.title}" onerror="this.parentElement.innerHTML='<div style=\'color:white;font-size:4em;\'>👗</div>'">
                    </div>
                    <div class="outfit-content">
                        <div class="outfit-title">${outfit.title}</div>
                        <div class="outfit-items">
                            <strong>The Look:</strong>
                            ${outfit.items}
                        </div>
                        <div class="outfit-desc">${outfit.desc}</div>
                        <div class="tags">
                            ${outfit.tags.map(tag => `<span class="tag">${tag}</span>`).join('')}
                        </div>
                        <a href="#" class="shopping-link" onclick="alert('This would open shopping results for: ${outfit.shopping}'); return false;">
                            🛍️ Shop Similar Items
                        </a>
                    </div>
                `;
                suggestions.appendChild(card);
            });
        }
    </script>
</body>
</html>
