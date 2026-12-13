# skills

Two Claude skills for design work: clean interfaces and simple logos. Install them and Claude follows the rules whenever it designs or reviews.

## clean-ui

<a href="skills/clean-ui/SKILL.md"><img src="skills/clean-ui/assets/banner.webp" alt="Clean UI: no borders, no shadows, clear hierarchy" width="100%"></a>

**[clean-ui](skills/clean-ui/SKILL.md)** is for interfaces: no borders, no shadows, small padding, clear hierarchy, clean drawers, real colour, no placeholders.

<p>
<a href="skills/clean-ui/SKILL.md#examples"><img src="assets/clean-ui-update-night.webp" alt="Filters and tools in the Update Night directory" width="32%"></a>
<a href="skills/clean-ui/SKILL.md#examples"><img src="assets/clean-ui-titan.webp" alt="Stat tiles on the Titan Statistics page" width="32%"></a>
<a href="skills/clean-ui/SKILL.md#examples"><img src="assets/clean-ui-orchard.webp" alt="Feature cards on the Orchard site" width="32%"></a>
</p>
<p>
<a href="skills/clean-ui/SKILL.md#examples"><img src="assets/clean-ui-jiaweing.webp" alt="Lists on jiaweing.com" width="49%"></a>
<a href="skills/clean-ui/SKILL.md#examples"><img src="assets/clean-ui-backstage.webp" alt="The price card on the Backstage site" width="49%"></a>
</p>

From live sites: filters with their counts from [Update Night](https://app.updatenight.com/directory), a social network for builders; borderless stat tiles from [Titan](https://hype.titan.tf/stats), a network of Team Fortress 2 servers; borderless cards from [Orchard](https://orchard.jiaweing.com), a Windows app for Apple keyboards; lists with no cards from [jiaweing.com](https://jiaweing.com), a personal site; and a price larger than its label from [Backstage](https://backstage.amajor.ai), an open-source design and video app.

## logo-design

<a href="skills/logo-design/SKILL.md"><img src="skills/logo-design/assets/banner.webp" alt="Logo design: one idea, one colour, readable at 16 px" width="100%"></a>

**[logo-design](skills/logo-design/SKILL.md)** is for logos, app icons and wordmarks: one idea, one colour, readable at 16 px, padded, with a matching wordmark.

<p>
<a href="skills/logo-design/SKILL.md#examples"><img src="assets/logo-orchard.webp" alt="The Orchard mark" width="32%"></a>
<a href="skills/logo-design/SKILL.md#examples"><img src="assets/logo-backstage.webp" alt="The Backstage mark" width="32%"></a>
<a href="skills/logo-design/SKILL.md#examples"><img src="assets/logo-installer.webp" alt="The Orchard installer art" width="32%"></a>
</p>

From live products: [Orchard](https://orchard.jiaweing.com/brand/), a Windows app for Apple keyboards, with petals around a keycap; [Backstage](https://backstage.amajor.ai/brand), a screen recorder, with a curtain and a record light that make a b; and Orchard's installer art, before and after.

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

Each skill is a folder with one `SKILL.md` and the pictures it shows. The file has a name, a line saying when to use it, live examples, then the rules with do and don't examples.

```
skills/
  clean-ui/
    SKILL.md
    assets/
  logo-design/
    SKILL.md
    assets/
assets/
```

The `assets` folder at the top holds the small pictures on this page.

## License

[MIT](LICENSE)
