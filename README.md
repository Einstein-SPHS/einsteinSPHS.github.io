# einsteinSPHS.github.io
Awarded Patriots: Shining Stars of India
# Updating HTML to simple image + text format without QR codes

simple_html = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shining Stars of India - Einstein House SPHS</title>
<style>
body {
    font-family: Arial, sans-serif;
    background-color: #fff;
    margin: 0;
    padding: 0;
}
header {
    text-align: center;
    background: linear-gradient(to right, #ff9933, #ffffff, #138808);
    padding: 20px;
}
header h1 {
    margin: 0;
    font-size: 2em;
}
header h2 {
    margin: 5px 0 0;
    font-size: 1.2em;
}
section {
    padding: 20px;
}
h2 {
    text-align: center;
    color: #ff6600;
}
.profile {
    display: flex;
    align-items: center;
    background-color: #f9f9f9;
    border: 1px solid #ccc;
    border-radius: 8px;
    padding: 10px;
    margin: 10px 0;
}
.profile img {
    width: 80px;
    height: 80px;
    border-radius: 50%;
    object-fit: cover;
    margin-right: 15px;
    border: 2px solid #138808;
}
.profile div {
    flex: 1;
}
.profile h3 {
    margin: 0;
    color: #006400;
}
footer {
    text-align: center;
    padding: 10px;
    background-color: #eee;
    margin-top: 20px;
}
</style>
</head>
<body>
<header>
    <h1>Einstein House - St. Paul's High School</h1>
    <h2>Awarded Prizes Holder Shining Stars of India Based on Patriotism</h2>
</header>

<section>
    <h2>Patriots & Leaders</h2>
"""

# Adding all patriots with placeholder images
all_patriots = [
    ("Dr. B. R. Ambedkar", "Architect of the Indian Constitution, Bharat Ratna (1990)."),
    ("Sardar Vallabhbhai Patel", "The 'Iron Man of India,' united princely states, Bharat Ratna (1991)."),
    ("Subhas Chandra Bose", "INA leader, Bharat Ratna (1992, posthumous – later withdrawn due to controversy)."),
    ("Lal Bahadur Shastri", "Former PM, slogan 'Jai Jawan, Jai Kisan,' Bharat Ratna (1966)."),
    ("Captain Vikram Batra (PVC)", "Kargil War hero, Param Vir Chakra (1999)."),
    ("Major Somnath Sharma (PVC)", "First Param Vir Chakra awardee (1947)."),
    ("Sarojini Naidu", "Freedom fighter, poet, Bharat Ratna (posthumous recognition)."),
    ("Indira Gandhi", "PM during 1971 war, Bharat Ratna (1971).")
]

for name, desc in all_patriots:
    simple_html += f"""
    <div class="profile">
        <img src="images/placeholder.png" alt="{name}">
        <div>
            <h3>{name}</h3>
            <p>{desc}</p>
        </div>
    </div>
    """

simple_html += """
</section>

<footer>
    <p>© 2025 Einstein House - St. Paul's High School</p>
</footer>
</body>
</html>
"""

# Save HTML and placeholder image
os.makedirs(f"{site_dir}/images", exist_ok=True)
with open(f"{site_dir}/index.html", "w", encoding="utf-8") as f:
    f.write(simple_html)

# Create a simple placeholder image
from PIL import Image, ImageDraw

img = Image.new("RGB", (80, 80), color=(200, 200, 200))
draw = ImageDraw.Draw(img)
draw.text((10, 35), "Photo", fill=(0,0,0))
img.save(f"{site_dir}/images/placeholder.png")

# Zip the folder
zip_path = "/mnt/data/einsteinSPHS_simple_site.zip"
with ZipFile(zip_path, "w") as zipf:
    for root, dirs, files in os.walk(site_dir):
        for file in files:
            zipf.write(os.path.join(root, file),
                       os.path.relpath(os.path.join(root, file), site_dir))

zip_path
