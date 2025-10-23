# IQ Deluxe - Adversarial IQ Practice Test

A deliberately frustrating web experience disguised as a legitimate IQ test. The interface actively works against users while maintaining the appearance of professional psychological assessment.

## The Concept

This single-page web application presents itself as a "Professional Intelligence Assessment" but is secretly adversarial. The harder users try to succeed, the more the system fights back.

## Features

### The Deception
- **Professional appearance**: Clean, modern UI with gradients, progress bars, and official-sounding language
- **Legitimate framing**: Badges claiming "VALIDATED • SCIENTIFICALLY CALIBRATED"
- **12 questions**: Mix of classic riddles, logic puzzles, and genuinely ambiguous scenarios

### The Adversarial Mechanics

1. **Answer Switching (70% probability)**
   - After user selects an answer, there's a 70% chance it switches to a different option
   - Subtle "shimmer" animation hints something happened
   - The option label (A, B, C, D) changes to reflect the new answer

2. **Universal Condescension**
   - Every answer is marked as incorrect
   - Feedback is condescending regardless of choice: "A person of average intelligence would have..."
   - Each answer has custom insulting feedback

3. **Descending Score**
   - Starts at 137 (implying "gifted" initial assessment)
   - Decreases 3-10 points per question
   - Final score clamped to 45-85 range
   - Results text delivers crushing verdict about cognitive deficiencies

4. **Vague Questions**
   - Questions include impossible scenarios, trick questions, and logical traps
   - Many have no truly "correct" answer
   - Some mix concepts inappropriately (speed + color)

## Technical Implementation

- **Single HTML file**: Everything embedded (HTML + CSS + JavaScript)
- **No dependencies**: Runs entirely in browser
- **Responsive design**: Works on mobile and desktop
- **Modern CSS**: Gradients, animations, smooth transitions

## Usage

Simply open `index.html` in any modern web browser.

## The Experience

Users should progress through:
1. **Engagement** - Looks professional, they take it seriously
2. **Confusion** - "Wait, did that answer just change?"
3. **Frustration** - Condescending feedback, declining score
4. **Realization** - This is absurd... but I'll finish anyway
5. **Completion** - Final insulting verdict

Target engagement: 10-15 minutes of delightful futility.

## Philosophy

This celebrates absurdity for absurdity's sake. Users discover they're fighting a rigged system, but the endearing frustration keeps them engaged. It's a commentary on meaningless assessments and the arbitrary nature of standardized testing.

---

**Note**: This is satire/entertainment. Not an actual IQ test. Please don't use this to assess anyone's actual intelligence.
