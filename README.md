# webpagge
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Admin Media Dashboard</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: white;
            padding: 30px 0;
            text-align: center;
            border-radius: 0 0 15px 15px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            margin-bottom: 30px;
        }

        .logo-container {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 15px;
        }

        .logo {
            font-size: 42px;
            font-weight: bold;
            margin-right: 15px;
            background: white;
            color: #6a11cb;
            width: 70px;
            height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .brand {
            text-align: left;
        }

        .brand h1 {
            font-size: 36px;
            margin-bottom: 5px;
        }

        .tagline {
            font-size: 18px;
            font-weight: 300;
            opacity: 0.9;
        }

        /* Tab Navigation */
        .tabs {
            display: flex;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            margin-bottom: 30px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }

        .tab {
            flex: 1;
            padding: 15px 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            border-bottom: 3px solid transparent;
        }

        .tab:hover {
            background: #f8f9fa;
        }

        .tab.active {
            color: #2575fc;
            border-bottom: 3px solid #2575fc;
        }

        /* Content Sections */
        .content-section {
            display: none;
            background: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            margin-bottom: 30px;
        }

        .content-section.active {
            display: block;
        }

        .section-title {
            font-size: 24px;
            margin-bottom: 20px;
            color: #2575fc;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }

        /* Upload Form */
        .upload-form {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
        }

        .form-control {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 16px;
        }

        textarea.form-control {
            min-height: 120px;
            resize: vertical;
        }

        .btn {
            background: #2575fc;
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn:hover {
            background: #1a68e3;
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }

        .btn-danger {
            background: #e74c3c;
        }

        .btn-danger:hover {
            background: #c0392b;
        }

        .btn-edit {
            background: #f39c12;
        }

        .btn-edit:hover {
            background: #d35400;
        }

        /* Media Grid */
        .media-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .media-item {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease;
        }

        .media-item:hover {
            transform: translateY(-5px);
        }

        .media-preview {
            height: 180px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            background: #f8f9fa;
        }

        .media-preview img,
        .media-preview video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .story-preview {
            padding: 15px;
            height: 180px;
            overflow: hidden;
            background: #f8f9fa;
        }

        .story-preview h3 {
            margin-bottom: 10px;
            color: #2575fc;
        }

        .story-preview p {
            color: #666;
            font-size: 14px;
            line-height: 1.5;
        }

        .media-info {
            padding: 15px;
        }

        .media-title {
            font-weight: 600;
            margin-bottom: 8px;
            font-size: 16px;
        }

        .media-actions {
            display: flex;
            justify-content: space-between;
            margin-top: 10px;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            color: #777;
            font-size: 14px;
            border-top: 1px solid #eee;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .media-grid {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }

            .brand h1 {
                font-size: 28px;
            }

            .tagline {
                font-size: 16px;
            }
        }

        @media (max-width: 480px) {
            .tabs {
                flex-direction: column;
            }

            .media-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>
    <header>
        <div class="container">
            <div class="logo-container">
                <div class="logo">M</div>
                <div class="brand">
                    <h1>MediaHub</h1>
                    <p class="tagline">Your Central Content Management System</p>
                </div>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="tabs">
            <div class="tab active" data-target="images">Images</div>
            <div class="tab" data-target="videos">Videos</div>
            <div class="tab" data-target="stories">Stories</div>
        </div>

        <!-- Images Section -->
        <div class="content-section active" id="images">
            <h2 class="section-title">Manage Images</h2>

            <div class="upload-form">
                <h3>Upload New Image</h3>
                <div class="form-group">
                    <label for="image-title">Image Title</label>
                    <input type="text" id="image-title" class="form-control" placeholder="Enter image title">
                </div>
                <div class="form-group">
                    <label for="image-file">Select Image</label>
                    <input type="file" id="image-file" class="form-control" accept="image/*">
                </div>
                <button class="btn" id="upload-image">Upload Image</button>
            </div>

            <div class="media-grid" id="images-grid">
                <!-- Sample Images -->
                <div class="media-item">
                    <div class="media-preview">
                        <img src="https://via.placeholder.com/300x200/3498db/ffffff?text=Nature" alt="Nature">
                    </div>
                    <div class="media-info">
                        <div class="media-title">Nature Landscape</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>

                <div class="media-item">
                    <div class="media-preview">
                        <img src="https://via.placeholder.com/300x200/e74c3c/ffffff?text=City" alt="City">
                    </div>
                    <div class="media-info">
                        <div class="media-title">City Skyline</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Videos Section -->
        <div class="content-section" id="videos">
            <h2 class="section-title">Manage Videos</h2>

            <div class="upload-form">
                <h3>Upload New Video</h3>
                <div class="form-group">
                    <label for="video-title">Video Title</label>
                    <input type="text" id="video-title" class="form-control" placeholder="Enter video title">
                </div>
                <div class="form-group">
                    <label for="video-file">Select Video</label>
                    <input type="file" id="video-file" class="form-control" accept="video/*">
                </div>
                <button class="btn" id="upload-video">Upload Video</button>
            </div>

            <div class="media-grid" id="videos-grid">
                <!-- Sample Videos -->
                <div class="media-item">
                    <div class="media-preview">
                        <video controls>
                            <source src="#" type="video/mp4">
                            Your browser does not support the video tag.
                        </video>
                    </div>
                    <div class="media-info">
                        <div class="media-title">Product Demo</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>

                <div class="media-item">
                    <div class="media-preview">
                        <video controls>
                            <source src="#" type="video/mp4">
                            Your browser does not support the video tag.
                        </video>
                    </div>
                    <div class="media-info">
                        <div class="media-title">Company Overview</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Stories Section -->
        <div class="content-section" id="stories">
            <h2 class="section-title">Manage Stories</h2>

            <div class="upload-form">
                <h3>Create New Story</h3>
                <div class="form-group">
                    <label for="story-title">Story Title</label>
                    <input type="text" id="story-title" class="form-control" placeholder="Enter story title">
                </div>
                <div class="form-group">
                    <label for="story-content">Story Content</label>
                    <textarea id="story-content" class="form-control" placeholder="Write your story here..."></textarea>
                </div>
                <button class="btn" id="upload-story">Publish Story</button>
            </div>

            <div class="media-grid" id="stories-grid">
                <!-- Sample Stories -->
                <div class="media-item">
                    <div class="story-preview">
                        <h3>Our Journey Begins</h3>
                        <p>It all started in a small garage with just two people and a big dream. We wanted to create
                            something that would make a difference in people's lives...</p>
                    </div>
                    <div class="media-info">
                        <div class="media-title">Our Journey Begins</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>

                <div class="media-item">
                    <div class="story-preview">
                        <h3>Product Innovation</h3>
                        <p>After months of research and development, we finally launched our flagship product. The
                            response has been overwhelming and we're grateful for...</p>
                    </div>
                    <div class="media-info">
                        <div class="media-title">Product Innovation</div>
                        <div class="media-actions">
                            <button class="btn btn-edit">Edit</button>
                            <button class="btn btn-danger">Delete</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <div class="container">
            <p>© 2023 MediaHub Admin Dashboard. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Tab functionality
        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', () => {
                // Remove active class from all tabs and sections
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                document.querySelectorAll('.content-section').forEach(s => s.classList.remove('active'));

                // Add active class to clicked tab and corresponding section
                tab.classList.add('active');
                const targetId = tab.getAttribute('data-target');
                document.getElementById(targetId).classList.add('active');
            });
        });

        // Upload functionality (placeholder - in a real app, this would connect to a backend)
        document.getElementById('upload-image').addEventListener('click', () => {
            const title = document.getElementById('image-title').value;
            const file = document.getElementById('image-file').files[0];

            if (title && file) {
                alert(`Image "${title}" uploaded successfully!`);
                // In a real app, you would send this data to a server
                document.getElementById('image-title').value = '';
                document.getElementById('image-file').value = '';
            } else {
                alert('Please provide both a title and an image file.');
            }
        });

        document.getElementById('upload-video').addEventListener('click', () => {
            const title = document.getElementById('video-title').value;
            const file = document.getElementById('video-file').files[0];

            if (title && file) {
                alert(`Video "${title}" uploaded successfully!`);
                // In a real app, you would send this data to a server
                document.getElementById('video-title').value = '';
                document.getElementById('video-file').value = '';
            } else {
                alert('Please provide both a title and a video file.');
            }
        });

        document.getElementById('upload-story').addEventListener('click', () => {
            const title = document.getElementById('story-title').value;
            const content = document.getElementById('story-content').value;

            if (title && content) {
                alert(`Story "${title}" published successfully!`);
                // In a real app, you would send this data to a server
                document.getElementById('story-title').value = '';
                document.getElementById('story-content').value = '';
            } else {
                alert('Please provide both a title and story content.');
            }
        });

        // Delete functionality
        document.querySelectorAll('.btn-danger').forEach(button => {
            button.addEventListener('click', function () {
                const mediaItem = this.closest('.media-item');
                const mediaTitle = mediaItem.querySelector('.media-title').textContent;

                if (confirm(`Are you sure you want to delete "${mediaTitle}"?`)) {
                    mediaItem.remove();
                    alert(`"${mediaTitle}" has been deleted.`);
                }
            });
        });

        // Edit functionality
        document.querySelectorAll('.btn-edit').forEach(button => {
            button.addEventListener('click', function () {
                const mediaItem = this.closest('.media-item');
                const mediaTitle = mediaItem.querySelector('.media-title').textContent;

                alert(`Edit functionality for "${mediaTitle}" would open in a real application.`);
                // In a real app, this would open a modal or form to edit the item
            });
        });
    </script>
</body>

</html>
