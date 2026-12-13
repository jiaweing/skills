# skills

Claude skills that hold Jia Wei's design laws. Install them and Claude follows the laws whenever it designs or reviews.

| Skill | Use it for |
| --- | --- |
| [clean-ui](skills/clean-ui/SKILL.md) | Interfaces: no borders, no shadows, small padding, clear hierarchy, clean drawers, real colour, no placeholders. |
| [logo-design](skills/logo-design/SKILL.md) | Logos, app icons and wordmarks: one idea, one colour, readable at 16 px, padded, with a matching rounded wordmark. |

## Install

One line, for every project on your computer:

```sh
npx skills add jiaweing/skills -g -a claude-code -y
```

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
