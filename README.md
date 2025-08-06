# ProQuest Dissertation LaTeX Template

A complete LaTeX template for dissertations that meets all ProQuest formatting requirements. This is a ready-to-use LaTeX project that you can directly clone and start writing your dissertation.

## ✅ ProQuest Compliance

This template fully complies with ProQuest formatting requirements:
- ✅ 12-point Times New Roman font
- ✅ 1-inch margins on all sides
- ✅ Double spacing for main text
- ✅ Proper page numbering (Roman numerals for preliminary pages, Arabic for main content)
- ✅ Single spacing for bibliography and appendix
- ✅ All fonts embedded in PDF
- ✅ AER (American Economic Review) citation format

## Quick Start

1. **Clone this repository**
2. **Replace placeholder content** (see [Required Customizations](#required-customizations) below)
3. **Add your research content** to chapters
4. **Update bibliography** with your references
5. **Compile with LaTeX** (preferably using LaTeX Workshop [[memory:4264222]])
6. **Review the generated PDF** for completeness

## Directory Structure

```
├── dissertation.tex          # Main document file
├── abstract_content.tex      # Abstract content ⚠️ REQUIRES CUSTOMIZATION
├── bibliography.bib          # References and citations ⚠️ REQUIRES CUSTOMIZATION
├── figures/                  # Figures and diagrams
│   ├── sample_diagram.tex   # Example: Market equilibrium diagram
│   └── research_framework.tex # Example: Research framework
├── preliminary/              # Front matter pages
│   ├── title_page.tex       # Title page ⚠️ REQUIRES CUSTOMIZATION
│   ├── signature_page.tex   # Signature page ⚠️ REQUIRES CUSTOMIZATION
│   ├── abstract_formal.tex  # Abstract page ⚠️ REQUIRES CUSTOMIZATION
│   ├── acknowledgments.tex  # Acknowledgments ⚠️ REQUIRES CUSTOMIZATION
│   ├── table_of_contents.tex # Auto-generated
│   ├── list_of_figures.tex  # Auto-generated
│   ├── list_of_tables.tex   # Auto-generated
│   ├── list_of_abbreviations.tex # Optional ⚠️ REQUIRES CUSTOMIZATION
│   └── dedication.tex       # Optional ⚠️ REQUIRES CUSTOMIZATION
├── chapters/                 # Your dissertation chapters ⚠️ REQUIRES CUSTOMIZATION
│   ├── introduction.tex     # Chapter 1: Introduction (with figure examples)
│   ├── literature.tex       # Chapter 2: Literature Review
│   ├── methodology.tex      # Chapter 3: Methodology
│   ├── results.tex          # Chapter 4: Results
│   └── conclusion.tex       # Chapter 5: Conclusion
├── appendix/                 # Appendices
│   └── additional_tables.tex
└── proquest_format/          # Reference materials
    ├── proquest_formatting_guidelines.md
    ├── dissertation_template_phd_2023.docx
    └── guidelines-prep-of-thesis-dissertation.pdf
```

## Compilation

### Using LaTeX Workshop (Recommended)
If you're using VS Code with LaTeX Workshop extension, simply open `dissertation.tex` and use the build commands in the extension.

### Manual Compilation
```bash
pdflatex dissertation.tex
bibtex dissertation
pdflatex dissertation.tex
pdflatex dissertation.tex
```

## Reference Materials

The `proquest_format/` directory contains the original ProQuest formatting guidelines and templates for reference:
- Official ProQuest formatting guidelines (PDF)
- Sample dissertation template (DOCX)
- Formatting requirements documentation (MD)

These materials are kept for reference to ensure continued compliance with ProQuest standards.

## Required Customizations

⚠️ **Before compiling your dissertation, you MUST replace all placeholder content marked with `[brackets]`:**

### 📋 Personal Information (Required)

**File: `preliminary/title_page.tex`**
- `[YOUR DISSERTATION TITLE HERE]` - Your full dissertation title
- `[YOUR FULL NAME]` - Your complete legal name
- `[Your Department]` - Your academic department
- `[Your University]` - Your university name
- `[Month Year]` - Graduation month and year

**File: `preliminary/signature_page.tex`**
- `[Your University]` - Your university name
- `[Your Full Name]` - Your complete legal name
- `[Advisor Name]` - Your dissertation advisor's name
- `[Your Department]` - Your department (appears 3 times)
- `[Committee Member 1]` - First committee member's name
- `[Committee Member 2]` - Second committee member's name
- `[Outside Member]` - External committee member's name
- `[Department Name]` - Outside member's department
- `[University/Institution Affiliation]` - Outside member's institution
- `[Dean Name]` - Graduate school dean's name

**File: `preliminary/abstract_formal.tex`**
- `[Your Dissertation Title Here]` - Same as title page
- `[Your Full Name]` - Your complete legal name
- `[Your Department]` - Your department name
- `[Your University]` - Your university name
- `[Year]` - Graduation year

### 📝 Content (Required)

**File: `abstract_content.tex`**
- Replace the entire placeholder text with your actual abstract (250-350 words recommended)
- `[insert 5-7 relevant keywords separated by commas]` - Your research keywords

**File: `preliminary/acknowledgments.tex`**
- Replace the placeholder text with your personal acknowledgments

**All files in `chapters/` directory:**
- Replace all `[Insert your content here...]` placeholders with your actual research content
- Keep the example figures or replace them with your own

**File: `bibliography.bib`**
- Replace example references with your actual citations
- Keep the AER format for economic papers

### 🔧 Optional Customizations

**File: `preliminary/list_of_abbreviations.tex` (Optional)**
- Uncomment the line `\input{preliminary/list_of_abbreviations.tex}` in `dissertation.tex`
- Replace example abbreviations with your actual abbreviations
- Delete if not needed

**File: `preliminary/dedication.tex` (Optional)**
- Uncomment the line `\input{preliminary/dedication.tex}` in `dissertation.tex`  
- Add your dedication text
- Delete if not needed

### 📊 Figures and Tables

**Figures directory:**
- Replace `figures/sample_diagram.tex` and `figures/research_framework.tex` with your own figures
- Add new figure files as needed
- Update figure references in your chapters

## Getting Started Workflow

1. ✅ **Replace all personal information** in preliminary pages
2. ✅ **Write your abstract** in `abstract_content.tex`  
3. ✅ **Replace chapter placeholder content** with your research
4. ✅ **Add your references** to `bibliography.bib`
5. ✅ **Add your figures** to the `figures/` directory
6. ✅ **Customize optional pages** (abbreviations, dedication) if needed
7. ✅ **Compile and review** the final PDF

## Working with Figures

The template includes examples of how to create and reference figures:

### Using TikZ Diagrams
Store your TikZ diagrams as separate `.tex` files in the `figures/` directory:
```latex
\begin{figure}[H]
    \centering
    \input{figures/your_diagram.tex}
    \caption{Your Figure Caption}
    \label{fig:your_label}
\end{figure}
```

### External Images
For external images (PNG, JPG, PDF), place them in the `figures/` directory and reference them:
```latex
\begin{figure}[H]
    \centering
    \includegraphics[width=0.8\textwidth]{figures/your_image.png}
    \caption{Your Figure Caption}
    \label{fig:your_label}
\end{figure}
```

### Example Figures
The template includes two example figures in Chapter 1:
- **Research Framework**: A conceptual diagram showing research methodology flow
- **Market Equilibrium**: An economic diagram with supply and demand curves

These examples demonstrate how figures appear in the List of Figures and can be cross-referenced in the text.

## ⚠️ Important Notes

### Things You Should NOT Change

- **Do NOT add `\chapter*{Table of Contents}` to `preliminary/table_of_contents.tex`** - The `\tableofcontents` command automatically generates the correct title
- **Do NOT modify the `\tableofcontents`, `\listoffigures`, or `\listoftables` commands** - These automatically generate content and titles
- **Do NOT change font settings, margins, or spacing** - These are configured for ProQuest compliance
- **Do NOT change page numbering settings** - Roman numerals for preliminary pages and Arabic numerals for main content are required

### Files That Auto-Generate Content

These files automatically generate their content and should not be manually edited:
- `preliminary/table_of_contents.tex` - Auto-generates from chapter and section titles
- `preliminary/list_of_figures.tex` - Auto-generates from figure captions
- `preliminary/list_of_tables.tex` - Auto-generates from table captions
- `dissertation.toc`, `dissertation.lof`, `dissertation.lot` - LaTeX auxiliary files

### Citation Format

- Uses **AER (American Economic Review)** citation format
- In-text citations: `\citet{author2023}` → Author (2023)
- Parenthetical citations: `\citep{author2023}` → (Author, 2023)
- Perfect for economics dissertations

## Compilation Tips

1. **First compilation may show warnings** - This is normal for cross-references
2. **Run compilation 2-3 times** to resolve all references and generate lists
3. **Bibliography requires bibtex step**: `pdflatex → bibtex → pdflatex → pdflatex`
4. **Use LaTeX Workshop for automatic compilation** - It handles the build sequence automatically

## Troubleshooting

**Problem**: "Undefined references" warnings
**Solution**: Compile the document 2-3 times in sequence

**Problem**: Bibliography not appearing
**Solution**: Ensure you have references in `bibliography.bib` and cited them using `\cite{}, \citet{}, or \citep{}`

**Problem**: List of Figures/Tables empty
**Solution**: Make sure your figures/tables have `\caption{}` and `\label{}` commands

## Legal and Compliance Notes

**Disclaimer**: This template follows publicly available ProQuest formatting requirements and academic standards. It is provided for educational and research purposes. Users are responsible for ensuring compliance with their institution's specific requirements.

**Format Compliance**: This template implements publicly documented formatting standards. The LaTeX code is original work and does not copy any proprietary content from ProQuest or other sources.

**No Warranty**: This template is provided "as is" without warranty of any kind. Users should verify all formatting requirements with their institution before submission.

## Support

This template is based on publicly available ProQuest formatting requirements. For questions about specific formatting requirements, refer to the guidelines in the `proquest_format/` directory or consult your institution's graduate school.
