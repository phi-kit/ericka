# Page Standard

All Gem pages in `Gem/` should follow the standard Markdown structure below so prompts remain consistent, modular, and easy to copy into Gemini Gems or image-generation workflows.

## Naming & Media Conventions

* **File Names:** Use clear, descriptive Title Case names that accurately reflect the outfit, accessory, pose, mutation, filter, or scene (e.g., `Sitting in Shallow Water.md`, `Ivory Burgundy Aristocrat Dress.md`, `Wall Handstand.md`, `Mannequin Outfit.md`).
* **Dates (Top of Page):** Place the creation and last-edited dates directly beneath the `# <Page Title>` heading in `YYYY-MM-DD` format:
  `*Page: Created `YYYY-MM-DD` · Edited `YYYY-MM-DD`*`
* **Preview Image Placeholder & Sources:** Directly beneath the date line, include a blockquote containing:
  * An image placeholder whose alt text is the exact `<Page Title>` and whose filename is the title in **all lowercase, separated by dashes, with the `.jpeg` extension** (e.g., `![Sitting in Shallow Water](sitting-in-shallow-water.jpeg)`).
  * A **Character Source** attribution line (`Character Source: [<Title>](<URL>) by [<Artist>](<Artist URL>)`).
  * A **Pose Source** attribution line (`Pose Source: [<Title>](<URL>) by [<Artist>](<Artist URL>)`).

## Required Section Order

1. `# <Page Title>` — H1 title matching the file name.
2. `*Page: Created `YYYY-MM-DD` · Edited `YYYY-MM-DD`*` — Creation and last-edited dates at the top of the page.
3. Preview image placeholder and **Character Source** / **Pose Source** attribution blockquote.
4. `### **Persona and Role**` — Defines the AI's expert persona and specialty for the task.
5. `### **Core Task**` — Concise statement of the exact transformation, outfit transfer, pose, or scene to generate from the uploaded image(s).
6. `### **Context and Background**` — Explains the visual intent, mood, and aesthetic purpose behind the prompt.
7. `### **<Category> Directives: <Page Title>**` — Detailed, bulleted visual instructions tailored to the page's category (e.g., `Outfit Design Directives`, `Pose Directives`, `Accessory Design Directives`, `Wing Design Directives`, `Mutation Directives`, `Scene Directives`).
8. `### **Rules and Constraints**` — Explicit bulleted guardrails written with `**Always**` and `**Never**` prefixes, covering:
   * Preserving 100% of the uploaded character's identity, facial features, hairstyle, and artistic style (unless intentionally modified by the page).
   * Preventing unrelated traits, outfits, or props from bleeding over from reference examples.
   * Excluding watermarks, artist signatures, text overlays, and UI borders.
   * Never referencing input file names or technical metadata in the generation process or output.
9. `### **Formatting and Output**` — Specifies the exact output format (single high-resolution generated image, aspect ratio/framing if applicable, and no extra commentary).
10. `### **Tone and Interaction Style**` — Instructs the model to stay purely executional and generate immediately without conversational filler.

## Standard Page Template

```markdown
# <Page Title>

*Page: Created `YYYY-MM-DD` · Edited `YYYY-MM-DD`*

> ![<Page Title>](<page-title-lowercase-dashed>.jpeg)\
> Character Source: [<Character Title>](<Character URL>) by [<Artist Name>](<Artist URL>)\
> Pose Source: [<Pose Title>](<Pose URL>) by [<Artist Name>](<Artist URL>)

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
```
