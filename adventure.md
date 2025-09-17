# CODE ADVENTURE 

**Author**: [YOUR NAME HERE]  

> 📖 **New to Markdown?** Use this [Markdown Guide](https://www.markdownguide.org/basic-syntax/) to learn the formatting you need!

> 👀 **Viewing Your Work**: 
> - **In VS Code**: Right-click this file and select "Open Preview" or press `Ctrl+Shift+V` (Windows) / `Cmd+Shift+V` (Mac)
> - **On GitHub**: After you commit and push, click on your `.md` file in GitHub to see it beautifully formatted!

---

## Getting Started

You are a programmer who needs to document a simple game! Practice markdown formatting while learning about **if statements** and **loops**.

---

**[TODO: Create a Chapter 1 header using ##]**

**[TODO: Create a section header for Character Setup using ###]**

**[TODO: Create a header for Basic Info using ####]**

**[TODO: Create a bulleted list with 4 items about your character (e.g., name, class, level)]**

**[TODO: Create a header for Skills Table using ####]**

**[TODO: Create a table with exactly 3 skills your character has]**

```
| Skill | Level (1-10) | Description |
|-------|--------------|-------------|
| [TODO] | [TODO] | [TODO] |
| [TODO] | [TODO] | [TODO] |
| [TODO] | [TODO] | [TODO] |
```

---

## Chapter 2: Game Logic

### Nested If Statement Challenge
**[TODO: Predict what this code will output, then put your answer in a code block]**

```python
# Game battle system
player_level = 5
enemy_strength = 3

if player_level > 3:
    if enemy_strength < 5:
        if player_level > enemy_strength:
            print("You win the battle!")
            print("Gained 10 experience points")
        else:
            print("Close fight, but you lost")
    else:
        print("Enemy too strong, you flee!")
else:
    print("You're too weak to fight")
```

#### **[TODO: Create a header for your prediction]**

**[TODO: Put the exact output in a code block like this:]**
```
Your predicted output here
```

### For Loop Challenge  
**[TODO: Predict what this loop will output]**

```python
# Counting experience points
for day in range(1, 4):
    exp_gained = day * 50
    print(f"Day {day}: You gained {exp_gained} experience!")
print("Training week complete!")
```

#### **[TODO: Create another header for this prediction]**

**[TODO: Put your prediction in a code block:]**
```
Your predicted output here
```

#### **[TODO: Create a numbered list analyzing each iteration]**

(Use this format: 1. Day 1: day=?, exp_gained=?)
