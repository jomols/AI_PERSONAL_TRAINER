# AI Anatomical Trainer & Muscle Mapper 

### A Biometric Motion Analysis Engine for Real-Time Kinesiology

---

## The Vision
* Most fitness trackers treat the human body as a simple point on a screen.
* I built this system to bridge the gap between Computer Vision and actual Biomechanics.
* It doesn't just count reps—it understands the musculoskeletal impact of **28 distinct poses** in real-time.

---

##  The Problem & The Solution
* **The Challenge:** High "Visual Ambiguity" (e.g., differentiating a Standard Squat from a Sumo Squat).
* **The Approach:** Moving away from "black box" models that guess incorrectly.
* **The Solution:** A custom **Spatial Logic Engine** using geometric heuristics and state-based classification.

---

##  Key Engineering Highlights

### 1. Trigonometric Motion Tracking
* Built a custom **Angle Calculation Engine** using `arctan2` logic.
* Monitors kinetic chains (Hip-Knee-Ankle) rather than simple pixel distances.
* **Size-Agnostic:** Operates with 100% accuracy regardless of whether the user is 5'2" or 6'4".

### 2. State-Based Classification (The "Logic Tree")
* Implemented a hierarchical filtering system to eliminate "Pose Hallucination."
* The AI first determines the body’s **State** (Standing, Horizontal, All-Fours, or Lying).
* This ensures a standing lunge is never confused with a floor-based stretch.

### 3. Dynamic Normalization (The "Living Ruler")
* Used **Shoulder-Width Ratios** to handle varying distances from the webcam.
* Uses the user’s own anatomy as a baseline to calculate relative spatial distances.
* Automatically distinguishes a Sumo Squat (Ratio > 1.8x) from a regular squat.

### 4. Zero-Flicker Stability (Temporal Smoothing)
* Addressed webcam noise using a **Sliding Window Buffer**.
* The system "votes" on the last 10 frames of data before displaying a label.
* Provides a smooth, professional-grade UI with zero flickering.

---

## Tech Stack & Tools
* **Language:** Python
* **Computer Vision:** MediaPipe (33 3D-Skeletal Landmarks), OpenCV
* **Mathematics:** NumPy (Vectorized Trigonometry)
* **Design Pattern:** Hierarchical Decision Trees

---

##  Architecture at a Glance
* **`calculate_angle`**: Vectorized math for stable joint-angle tracking.
* **`predict_workout`**: The core decision engine mapping coordinates to 28 poses.
* **`Anatomy Mapper`**: Real-time lookup system for targeted muscle groups (Glutes, Core, etc.).

---

##  About the Developer
* **Jomol S.** | Data Science Professional | Kochi, India
* Passionate about building **Explainable AI** for real-world physical challenges.
* Let's connect on [LinkedIn](https://www.linkedin.com/in/jomol-s/)!
