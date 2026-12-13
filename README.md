# skills

Two Claude skills for design work: clean interfaces and simple logos. Install them and Claude follows the rules whenever it designs or reviews.

- **[clean-ui](skills/clean-ui/SKILL.md)** for interfaces: no borders, no shadows, small padding, clear hierarchy, clean drawers, real colour, no placeholders.
- **[logo-design](skills/logo-design/SKILL.md)** for logos, app icons and wordmarks: one idea, one colour, readable at 16 px, padded, with a matching rounded wordmark.

## Install

```sh
npx skills add jiaweing/skills
```

It asks where to install. Add `-g -a claude-code -y` to skip the questions and install for every project, in `~/.claude/skills`.

Or copy the folders yourself:

```sh
git clone https://github.com/jiaweing/skills
mkdir -p ~/.claude/skills
cp -r skills/skills/* ~/.claude/skills/
```

On Windows PowerShell:

```powershell
git clone https://github.com/jiaweing/skills
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item skills\skills\* "$HOME\.claude\skills" -Recurse -Force
```

For one project only, copy the folders into `.claude/skills` inside that project.

## Use

Start a new Claude Code session. Claude loads a skill by itself when the work matches, or you can call one by name:

```
/clean-ui review the settings page
/logo-design draw three options for the app icon
```

## Layout

Each skill is a folder with one `SKILL.md`: a name, a line saying when to use it, then the rules with do and don't examples.

```
skills/
  clean-ui/SKILL.md
  logo-design/SKILL.md
```

## License

[MIT](LICENSE)
