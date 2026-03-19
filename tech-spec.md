# Dmultichoice Technical Specification

## Component Inventory

### shadcn/ui Components (Built-in)
- Button - CTAs and actions
- Card - Service cards, testimonial cards
- Input - Newsletter form
- Badge - Tags on service cards
- Sheet - Mobile navigation
- Separator - Visual dividers

### Custom Components
- Navbar - Fixed navigation with scroll behavior
- HeroSection - Full viewport hero with gradient
- SectionReveal - Scroll-triggered animation wrapper
- ServiceCard - Card with icon, title, description, tags
- TestimonialCard - Quote card with author info
- ProcessStep - Step card with number and content
- Footer - Multi-column footer

## Animation Implementation Table

| Animation | Library | Implementation Approach | Complexity |
|-----------|---------|------------------------|------------|
| Page load fade in | Framer Motion | AnimatePresence + motion.div with initial/animate | Low |
| Scroll reveal | Framer Motion | useInView hook + motion.div | Medium |
| Staggered children | Framer Motion | staggerChildren in parent variants | Medium |
| Navbar scroll effect | React hooks | useState + scroll event listener | Low |
| Card hover scale | Framer Motion | whileHover prop | Low |
| Button hover glow | CSS/Tailwind | hover:shadow + transition | Low |
| Text gradient | CSS | bg-gradient-to-r + bg-clip-text | Low |
| Float animation | Framer Motion | animate prop with y repeat | Low |

## Animation Library Choices

**Primary: Framer Motion**
- Best for React component animations
- Built-in scroll detection (useInView)
- Easy stagger animations
- whileHover, whileTap props
- AnimatePresence for mount/unmount

**Secondary: CSS/Tailwind**
- Simple hover transitions
- Gradient effects
- Basic transforms

## Project File Structure

```
src/
├── sections/
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── OurStory.tsx
│   ├── Benefits.tsx
│   ├── Services.tsx
│   ├── Products.tsx
│   ├── Process.tsx
│   ├── Testimonials.tsx
│   ├── CTA.tsx
│   └── Footer.tsx
├── components/
│   ├── SectionReveal.tsx
│   ├── ServiceCard.tsx
│   ├── TestimonialCard.tsx
│   └── ProcessStep.tsx
├── hooks/
│   └── useScrollPosition.ts
├── lib/
│   └── utils.ts
├── App.tsx
├── App.css
├── index.css
└── main.tsx
```

## Dependencies to Install

```bash
npm install framer-motion lucide-react
```

## Color Configuration (tailwind.config.js)

```javascript
colors: {
  background: '#000000',
  foreground: '#ffffff',
  accent: {
    DEFAULT: '#7c3aed',
    light: '#a78bfa',
  },
  muted: {
    DEFAULT: 'rgba(255, 255, 255, 0.6)',
    foreground: 'rgba(255, 255, 255, 0.8)',
  },
  card: {
    DEFAULT: 'rgba(255, 255, 255, 0.05)',
    border: 'rgba(255, 255, 255, 0.1)',
  }
}
```

## Animation Variants

### Fade In Up
```typescript
const fadeInUp = {
  hidden: { opacity: 0, y: 20 },
  visible: { 
    opacity: 1, 
    y: 0,
    transition: { duration: 0.6, ease: [0.4, 0, 0.2, 1] }
  }
}
```

### Stagger Container
```typescript
const staggerContainer = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
}
```

### Card Hover
```typescript
const cardHover = {
  scale: 1.02,
  transition: { duration: 0.3 }
}
```

## Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## Performance Considerations

- Use will-change on animated elements
- Prefer transform/opacity animations
- Lazy load images below fold
- Respect prefers-reduced-motion
