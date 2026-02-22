# rank-cat-candids: Authentic Cat Photography Ranking

## Overview

**rank-cat-candids** is a vector ranking function that evaluates and prioritizes cat photographs based on how authentically they capture genuine, unguarded moments. Rather than rewarding aesthetic perfection or technical polish, this function celebrates the raw, real-life moments that reveal cats as they truly are—their genuine personalities, authentic emotions, and natural behaviors.

The function synthesizes evaluations across four core dimensions to produce a comprehensive ranking that identifies which photographs most successfully document feline authenticity.

---

## Function Input

The function accepts an array of cat photo objects to be ranked. Each photo object contains:

```json
{
  "url": "string (required)",
  "title": "string (optional)",
  "photographer": "string (optional)"
}
```

**Parameters:**
- **url** (required): The direct URL to the cat photograph image file
- **title** (optional): A descriptive title or caption for the photograph
- **photographer** (optional): The name or attribution of the photographer who captured the image

**Example Input:**
```json
[
  {
    "url": "https://example.com/cat-napping.jpg",
    "title": "Afternoon Nap",
    "photographer": "Sarah Mitchell"
  },
  {
    "url": "https://example.com/cat-playing.jpg",
    "title": "Hunting Mode Engaged",
    "photographer": "James Chen"
  }
]
```

---

## Function Output

The function returns an array of scores (between 0 and 1) corresponding to each input photo, where higher scores indicate photos that more authentically capture candid moments. The scores sum to approximately 1.0, representing a probability distribution that ranks the photos relative to one another.

**Example Output:**
```json
[0.65, 0.35]
```

This indicates that the first photo is ranked significantly higher than the second photo for authenticity and candid capture.

---

## Core Evaluation Dimensions

### 1. **Authenticity and Natural Behavior**
The function evaluates whether the cat's pose, expression, behavior, and body language appear genuinely spontaneous and unscripted. It detects signs of human direction, staging, or artificial prompting by examining:
- Whether the moment would likely have occurred identically without a camera present
- Signs of forced positioning or awkward poses that suggest arrangement
- Natural engagement in real activities (scratching, napping, hunting, playing)

Photos showing cats in relaxed, comfortable states engaged in genuine activities score significantly higher than those showing awkward positioning or signs of being arranged for the camera.

### 2. **Emotional Expression and Personality**
The function assesses what the photograph reveals about the individual cat's nature and emotional state. It identifies and evaluates:
- Visible emotional states (vulnerability, playfulness, curiosity, contentment, mischief, etc.)
- Personality traits and individual character
- Authentic behavioral patterns specific to that particular cat
- Whether the moment reveals something meaningful about how this cat experiences the world

Photographs that capture meaningful emotional expressions and reveal distinct personality traits receive higher rankings than generic documentation of cat behavior.

### 3. **Visual Composition and Clarity**
While authenticity is paramount, technical execution matters when it serves the moment. The function evaluates whether:
- Framing effectively communicates the candid moment
- Focus clearly captures the cat's expression and behavior
- Lighting enhances visibility without distraction
- Overall composition supports rather than detracts from the genuine moment

High-quality composition that makes the authentic behavior and emotion clearly visible to viewers scores higher than technically perfect but less clear documentation.

### 4. **Moment Significance**
The function distinguishes between routine moments and those that truly matter. It assesses:
- Whether the captured instant represents a rare or distinctive behavior
- If the moment touches the heart or reveals something touching about the cat
- Whether it captures meaningful interactions or unusual situations
- If this is the kind of moment people would treasure and want to remember

Moments that are noteworthy, meaningful, rare, or emotionally resonant receive higher scores than routine, everyday documentation.

---

## Use Cases

### **Professional Photographers**
Identify your best candid work and understand what resonates as authentic cat photography. Use rankings to refine your approach to capturing genuine moments rather than staged content.

### **Publishing and Media**
Select photographs for articles, books, calendars, and features that demand authenticity. Ensure the images you publish tell true stories about real cat behavior and personalities rather than manufactured content.

### **Cat Rescue Organizations**
Highlight the real personalities and genuine temperaments of animals available for adoption. Show potential adopters authentic documentation of how individual cats actually behave, creating more meaningful connections between cats and their future families.

### **Social Media Communities**
Curate feeds and highlight the most meaningful contributions from community members. Surface the most authentic, treasured moments instead of algorithmically boosting artificial content farms and staged photography.

### **Personal Collections**
Evaluate your own cat photography to identify your most successful moments and understand which photos best capture the authentic personality and genuine life of your feline companion.

---

## Philosophy

rank-cat-candids operates under the philosophy that truth matters more than artifice, and that personality matters more than performance. It recognizes that the most beautiful and meaningful cat photographs are often those that are completely unplanned—where cameras simply bear witness to authentic life unfolding naturally.

In a world increasingly saturated with curated, filtered, and artificially arranged content, this function stands as an advocate for genuine documentation and celebrates photographers and cat lovers who recognize and capture the candid moments that truly matter.

---

## Technical Details

The function employs vector completion evaluation, utilizing advanced language models to assess each photograph across the four core dimensions. By evaluating which images the models recognize as most authentically candid, the function creates a nuanced ranking that reflects genuine candid photography quality.

The ranking process involves four distinct evaluation tasks, each focusing on one of the core dimensions. The results are aggregated to produce a final ranking that comprehensively reflects how well each photograph captures authenticity, emotional depth, compositional clarity, and moment significance.