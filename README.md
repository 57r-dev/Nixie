# Nixie

A quiet graphite dark theme for [Equicord](https://github.com/Equicord/Equicord) and Vencord. Violet for selection, amber for mentions, red for danger.

## Install

### Online (updates automatically)

1. Open **Settings → Themes** and turn on **Enable Online Themes**.
2. Add this URL, then enable Nixie under **Installed Themes**:

   ```
   https://raw.githubusercontent.com/57r-dev/Nixie/main/Nixie.theme.css
   ```

### Local file

1. Download [`Nixie.theme.css`](Nixie.theme.css).
2. Open **Settings → Themes → Local Themes → Open Themes Folder** and drop the file in.
3. Turn on **Nixie** in the list.

To update a local installation, replace the existing file in the same folder and click **Load missing Themes**. The online copy updates only when **Enable Online Themes** is on and the online copy is enabled under **Installed Themes**.

Use Discord's **Dark**, **Onyx** or **Midnight** appearance. Light mode isn't styled.

Nixie styles Discord's desktop channel tabs when available. Server folders use a single icon and a tinted tile based on the color in Discord's **Folder Settings**. This appearance works through the theme alone.

## Customize

Override any variable in **Settings → Themes → Edit QuickCSS**:

```css
:root {
    --nix-accent: #3b82f6;
    --nix-accent-strong: #2563eb;
    --nix-accent-soft: #93c5fd;
    --nix-accent-rgb: 59 130 246;
    --nix-server-radius: 50%;
}
```

| Variable | Default | What it changes |
|---|---|---|
| `--nix-bg-0` … `--nix-bg-4` | `#0b0b0e` … `#383840` | Backgrounds, darkest to lightest |
| `--nix-text`, `--nix-text-muted` | `#e6e6ea`, `#9d9da6` | Text |
| `--nix-accent` (+ `-strong`, `-soft`, `-rgb`) | `#957ee5` | Selection, focus, toggles |
| `--nix-mention` | `#e7af5c` | Mention badges and highlights |
| `--nix-danger` | `#e08381` | Danger text and buttons |
| `--nix-radius` | `8px` | Buttons, inputs, list items |
| `--nix-server-radius` | `12px` | Server icons (`50%` for circles) |
| `--nix-font` | Inter, then Segoe UI | Font (Inter is used if installed) |
| `--nix-diamond` | `1` | `0` hides the selection diamond in the settings sidebar |
