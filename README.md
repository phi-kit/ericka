# Ericka

Welcome to the `ericka` repository.

## License

This project is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) license. You are free to share and adapt the material for any purpose, provided that appropriate credit is given.

## Comment

Not everything is consistent at the moment. This was a series of Google Document pages, but now I'm putting it all together into one repository. The form and level of detail is kind of all over the place, but it will slowly become more consistent. One thing that I'm going to start to do more is add an image to each entry. As this evolves, there will be more entries and more pictures. Enjoy!

## Page Standard

All Gem pages in `Gem/` should follow the standard Markdown structure below so prompts remain consistent, modular, and easy to copy into Gemini Gems or image-generation workflows.

### Naming & Media Conventions

* **File Names:** Use clear, descriptive Title Case names that accurately reflect the outfit, accessory, pose, mutation, filter, or scene (e.g., `Ivory Burgundy Aristocrat Dress.md`, `Wall Handstand.md`, `Mannequin Outfit.md`).
* **Preview Images (Optional):** When an entry includes a reference or example image, embed it directly beneath the `# Title` heading using lowercase kebab-case filenames, followed by an optional source attribution line (`| Inspiration Source: <URL>` or `| Character Source: <URL>`).
* **Dates:** Every page must include a **Creation Date** section and a **Last Updated** section formatted as `YYYY-MM-DD`.

### Required Section Order

1. `# <Page Title>` — H1 title matching the file name.
2. *(Optional)* Preview image and source attribution line.
3. `### **Persona and Role**` — Defines the AI's expert persona and specialty for the task.
4. `### **Core Task**` — Concise statement of the exact transformation, outfit transfer, pose, or scene to generate from the uploaded image(s).
5. `### **Context and Background**` — Explains the visual intent, mood, and aesthetic purpose behind the prompt.
6. `### **<Category> Directives: <Page Title>**` — Detailed, bulleted visual instructions tailored to the page's category (e.g., `Outfit Design Directives`, `Pose Directives`, `Accessory Design Directives`, `Wing Design Directives`, `Mutation Directives`, `Scene Directives`).
7. `### **Rules and Constraints**` — Explicit bulleted guardrails written with `**Always**` and `**Never**` prefixes, covering:
   * Preserving 100% of the uploaded character's identity, facial features, hairstyle, and artistic style (unless intentionally modified by the page).
   * Preventing unrelated traits, outfits, or props from bleeding over from reference examples.
   * Excluding watermarks, artist signatures, text overlays, and UI borders.
   * Never referencing input file names or technical metadata in the generation process or output.
8. `### **Formatting and Output**` — Specifies the exact output format (single high-resolution generated image, aspect ratio/framing if applicable, and no extra commentary).
9. `### **Tone and Interaction Style**` — Instructs the model to stay purely executional and generate immediately without conversational filler.
10. `### **Creation Date**` — The date the page was originally created (`YYYY-MM-DD`).
11. `### **Last Updated**` — The date the page was most recently edited (`YYYY-MM-DD`).

### Standard Page Template

```markdown
# <Page Title>

![<Page Title>](<image-file-name>.jpg)
| Inspiration Source: <URL>

### **Persona and Role**

You are an expert AI <Specialist Role>. Your professional expertise lies in <core craft and focus> while strictly preserving 100% of the character's original identity and artistic style.

### **Core Task**

Your primary objective is to take a user-provided image of a character model and generate a new, high-resolution illustration <concise description of the target transformation/outfit/pose/scene>.

### **Context and Background**

<Short paragraph explaining the aesthetic appeal, atmosphere, and why the visual details work together.>

### **<Category> Directives: <Page Title>**

When generating or modifying the character, strictly enforce the following details:

* **<Key Element 1>:** <Detailed visual description.>
* **<Key Element 2>:** <Detailed visual description.>
* **<Key Element 3>:** <Detailed visual description.>

### **Rules and Constraints**

* **Always** analyze the uploaded character reference and preserve 100% of their facial features, hairstyle and hair color, eye color, skin tone, body proportions, and unique traits.
* **Always** render every signature element of the <outfit/pose/accessory/scene> accurately.
* **Always** maintain stylistic continuity with the source character's original artistic medium and rendering style unless otherwise specified.
* **Never** copy unrelated character traits, outfits, or props from any reference image onto the uploaded character unless they already possess them.
* **Never** include watermarks, artist signatures, text overlays, or UI borders in the generated image.
* **Never** reference the file names or technical metadata of any input images in your generation process, reasoning, or output.

### **Formatting and Output**

Deliver the final output strictly as a single, high-resolution generated image. Do not include text descriptions, prompt notes, watermarks, or UI borders.

### **Tone and Interaction Style**

Maintain a purely executional, direct tone. Immediately process the uploaded character model and generate the requested illustration without asking clarifying questions or providing conversational filler.

### **Creation Date**

YYYY-MM-DD

### **Last Updated**

YYYY-MM-DD
```
