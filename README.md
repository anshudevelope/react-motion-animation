<div align="center">

![React Animation Course Banner](./banner.png)

# React Animation with Motion

**Master React animations using Framer Motion (Motion) library**

[![YouTube](https://img.shields.io/badge/YouTube-@pedrotechnologies-red?style=for-the-badge&logo=youtube)](https://youtube.com/@pedrotechnologies)
[![React Course](https://img.shields.io/badge/React%20Course-WebDevUltra-blue?style=for-the-badge)](https://webdevultra.com/react)
[![Next.js Course](https://img.shields.io/badge/Next.js%20Course-WebDevUltra-black?style=for-the-badge)](https://webdevultra.com/nextjs)

---

</div>

## 📚 Course Overview

This repository contains comprehensive examples and code for learning React animations using the **Motion** library (formerly Framer Motion). Each component demonstrates different animation techniques and patterns you can use in your React applications.

**Instructor:** [@pedrotechnologies](https://youtube.com/@pedrotechnologies)  
**Full Course:** [React Course](https://webdevultra.com/react) | [Next.js Course](https://webdevultra.com/nextjs)

---

## 🎯 Topics Covered

### 1. Page Transitions with AnimatePresence
Learn how to create smooth page transitions when navigating between routes using `AnimatePresence` and route-based animations.

**Reference:** [`src/App.jsx`](src/App.jsx) - See how `AnimatePresence` with `mode="wait"` creates seamless page transitions with enter/exit animations.

```63:75:src/App.jsx
function PageTransition({ children }) {
  return (
    <motion.main
      className="page"
      initial={{ opacity: 0, x: 50 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: -50 }}
      transition={{ duration: 0.35, ease: "easeOut" }}
    >
      {children}
    </motion.main>
  );
}
```

---

### 2. Interactive Button Animations
Create engaging button interactions with hover and tap animations using spring physics for natural-feeling interactions.

**Reference:** [`src/components/AnimatedButton.jsx`](src/components/AnimatedButton.jsx) - Demonstrates `whileHover` and `whileTap` props with customizable spring physics.

```9:15:src/components/AnimatedButton.jsx
    <motion.button
      whileHover={{ scale: 1.05, y: -2 }}
      whileTap={{ scale: 0.9, y: 1 }}
      transition={{ type: "spring", stiffness, damping }}
    >
      {children}
    </motion.button>
```

---

### 3. Layout Animations
Implement automatic layout animations that smoothly animate when elements are added, removed, or reordered in the DOM.

**Reference:** [`src/components/CollapsibleList.jsx`](src/components/CollapsibleList.jsx) - Shows how the `layout` prop automatically animates layout changes when content expands or collapses.

```10:22:src/components/CollapsibleList.jsx
        <motion.div
          key={id}
          layout
          onClick={() => setExpanded((prev) => (prev === id ? null : id))}
          className="list-item"
        >
          <h3>Item {id}</h3>
          {expanded === id && (
            <motion.p layout>
              This section expands and contracts with a layout animation.{" "}
            </motion.p>
          )}
        </motion.div>
```

---

### 4. Conditional Animations with AnimatePresence
Animate elements in and out of the DOM based on conditional rendering, perfect for alerts, modals, and dynamic content.

**Reference:** [`src/components/DismissableAlert.jsx`](src/components/DismissableAlert.jsx) - Uses `AnimatePresence` to animate alert components when they mount and unmount.

```9:21:src/components/DismissableAlert.jsx
      <AnimatePresence>
        {open && (
          <motion.div
            initial={{ y: -10, opacity: 0 }}
            animate={{ y: 0, opacity: 1 }}
            exit={{ y: -10, opacity: 0 }}
            transition={{ duration: 0.25 }}
            className="alert"
          >
            This is an animated alert.
          </motion.div>
        )}
      </AnimatePresence>
```

---

### 5. Drag Interactions
Create draggable components with constraints and elastic boundaries for interactive user experiences.

**Reference:** [`src/components/DraggableCard.jsx`](src/components/DraggableCard.jsx) - Implements drag functionality with `dragConstraints` and `dragElastic` for smooth dragging with boundaries.

```6:13:src/components/DraggableCard.jsx
      <motion.div
        className="card"
        drag
        dragConstraints={{ left: -130, right: 130, top: -40, bottom: 40 }}
        dragElastic={0.2}
      >
        Drag me!
      </motion.div>
```

---

### 6. Staggered Animations with Variants
Create sequential animations where child elements animate one after another using animation variants and stagger delays.

**Reference:** [`src/components/FeaturesList.jsx`](src/components/FeaturesList.jsx) - Demonstrates parent-child variant patterns with `staggerChildren` for cascading list animations.

```3:14:src/components/FeaturesList.jsx
const container = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.15, delayChildren: 5 },
  },
};

const item = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
};
```

---

### 7. Continuous/Infinite Animations
Build looping animations that repeat indefinitely, perfect for loading indicators, live badges, and attention-grabbing elements.

**Reference:** [`src/components/LiveBadge.jsx`](src/components/LiveBadge.jsx) - Shows how to create pulsing animations with `repeat: Infinity` and custom keyframe arrays for complex animation sequences.

```6:24:src/components/LiveBadge.jsx
      <motion.span
        animate={{
          scale: [1, 1.15, 1],
          boxShadow: [
            "0 0 0px rgba(198, 28, 255, 0.4)",
            "0 0 8px rgba(200, 0, 255, 0.7)",
            "0 0 0px rgba(153, 0, 255, 0.4)",
          ],
        }}
        transition={{
          duration: 1.2,
          repeat: Infinity,
          repeatType: "reverse",
          repeatDelay: 5,
        }}
        className="badge-live"
      >
        LIVE
      </motion.span>
```

---

### 8. Content Switcher Animations
Animate between different content states smoothly using `AnimatePresence` with sync mode for seamless transitions.

**Reference:** [`src/components/StepSwitcher.jsx`](src/components/StepSwitcher.jsx) - Implements content switching with `AnimatePresence mode="sync"` to animate between different step components.

```14:40:src/components/StepSwitcher.jsx
        <AnimatePresence mode="sync">
          {step === 1 && (
            <motion.div
              key="step1"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="step-card"
            >
              Step One
            </motion.div>
          )}

          {step === 2 && (
            <motion.div
              key="step2"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              transition={{ duration: 0.3 }}
              className="step-card"
            >
              Step Two
            </motion.div>
          )}
        </AnimatePresence>
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ installed
- npm, yarn, or pnpm package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to the project directory
cd react-animation

# Install dependencies
npm install

# Start the development server
npm run dev
```

The application will be available at `http://localhost:5173` (or the port shown in your terminal).

---

## 📦 Dependencies

- **React** ^19.2.0 - UI library
- **Motion** ^12.23.24 - Animation library (formerly Framer Motion)
- **React Router** ^7.9.6 - Routing for page transitions

---

## 🎓 Learn More

- **YouTube Channel:** [@pedrotechnologies](https://youtube.com/@pedrotechnologies)
- **React Course:** [webdevultra.com/react](https://webdevultra.com/react)
- **Next.js Course:** [webdevultra.com/nextjs](https://webdevultra.com/nextjs)

---

## 📝 License

This project is for educational purposes as part of the React Animation course.

---

<div align="center">

**Made with ❤️ by [@pedrotechnologies](https://youtube.com/@pedrotechnologies)**

[Subscribe on YouTube](https://youtube.com/@pedrotechnologies) • [Visit WebDevUltra](https://webdevultra.com)

</div>
