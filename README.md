# StokGo Web Design

A reusable Codex skill for the white, gold and leaf-green design approved for StokGo 2.0. The [visual reference](skills/stokgo-web-design/references/desktop.png) shows the original. Open the [working example](skills/stokgo-web-design/assets/example.html) in a browser to see the same design applied to a service desk. Narrow the window to see each record become a labelled item.

## Use in a new project

> Guna $stokgo-web-design untuk bina portal tempahan. Ikut gaya StokGo dan guna logo projek ini.

The skill includes the approved screenshots, locally hosted fonts, reusable CSS and interaction guidance. It fits Blade, React and plain HTML. The source of truth is [SKILL.md](skills/stokgo-web-design/SKILL.md).

## Install from this checkout

From the repository root, link the skill into your personal Codex skills directory. The link picks up future changes from this checkout.

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
ln -s "$PWD/skills/stokgo-web-design" "$skills_dir/stokgo-web-design"
```

Open a new Codex session in the project you want to design and invoke `$stokgo-web-design`. To carry the skill to another machine, clone or copy this repository there and repeat the install.

The original project used Impeccable, Anthropic Frontend Design, Hallmark and Web Design Reviewer. This skill captures the decisions made during design review and runs independently.
