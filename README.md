# Elite NRG Pitches (swipe page)

Live: https://elitenrgteam.github.io/pitch/
Repo: https://github.com/elitenrgteam/pitch  (GitHub Pages via the "Deploy Pages" Actions workflow, same as pay-scale)

Built like the Pay Scale swipe page (../pay-scale-swipe, ../pay-scale-org): same layout, look
(logo + title, labeled dots, "1 / N", "Swipe left or right"), swipe/snap behavior, arrow keys and
desktop arrows, and the same base64-text image trick (the *.png files in site/ are base64 TEXT;
index.html fetches and decodes them in the browser). Pinch-zoom is allowed (no maximum-scale).

With only one slide the dots, the swipe hint and the arrows are hidden; the footer shows the
slide label and "1 / 1". With 2+ slides the labeled dots, "N / M" and "Swipe left or right" show,
as on the Pay Scale page.

## Slides now
1. VPP           pitches/1-vpp.pdf            = copy of ../pitch-v2/"Pitch (VPP).pdf"
2. Net Metering  pitches/2-net-metering.pdf   = copy of ../pitch-netmetering/"Pitch (Net Metering).pdf"

## Files
- slides.txt        the slide list, one slide per line, in swipe order:  Label | file
- build.py          builds site/ from slides.txt
- template.html     the page template (from the pay-scale index.html) with {{SLIDES}} / {{NAMES}} slots
- pitches/          source PDFs (+ 300 DPI PNG renders and script copies)
- site/             what is deployed: index.html, logo.png, N-label.png (base64), .github/workflows/pages.yml

Slides are rendered from the PDF at 300 DPI (1875x1967 px for the 450x472 pt pitch page), so the
text is exactly what is in the PDF; nothing is retyped.

## Add pitch 3 (or more)
1. Get the pitch as a one-page PDF in the same Pitch style. Either:
   - a PDF is supplied: save it as pitches/3-<name>.pdf, or
   - make it from a script .txt (same format as the pitch scripts: heading line with the mic emoji
     first, then the script, blank lines = paragraph gaps). Pick the builder by the heading emoji:
       heading "ELITE NRG PITCH (VPP) 🎤" (U+1F3A4):
         (cd ../pitch-v2 && cp NEW.txt script.txt ...)  -- simpler: use the swipe builder below
       The swipe builder runs the pitch-v2 builder (../pitch-v2/build_pitch_v2.py) on a temp copy:
         python3 build.py --make 3-<name> path/to/script.txt
       which writes pitches/3-<name>.pdf and pitches/3-<name>.png.
       NOTE: the pitch-v2 builder requires the heading emoji U+1F3A4 (🎤). A script whose heading
       uses 🎙️ (U+1F399 U+FE0F), like the Net Metering pitch, needs
       ../pitch-netmetering/build_pitch_netmetering.py instead:
         python3 ../pitch-netmetering/build_pitch_netmetering.py NEW.txt "pitches/3-<name>.pdf"
       then pdftoppm -r 300 -png -singlefile "pitches/3-<name>.pdf" pitches/3-<name>
     Needs: reportlab, pypdf, Pillow, fontTools (only for regenerating fonts), poppler's pdftoppm.
2. Add one line to slides.txt, e.g.

         Pitch 3 | pitches/3-<name>.pdf

   (a .txt can also be listed directly if its heading uses 🎤; it is laid out into a PDF on every build)
3. Rebuild:  python3 build.py
4. Deploy: push the contents of site/ to the main branch of elitenrgteam/pitch. The workflow
   redeploys automatically.

## Local preview
    rm -rf /tmp/pv && mkdir /tmp/pv && cp site/index.html /tmp/pv
    for f in site/*.png; do base64 -d $f > /tmp/pv/$(basename $f); done
    cd /tmp && python3 -m http.server 18765 --bind 127.0.0.1   # open http://127.0.0.1:18765/pv/
