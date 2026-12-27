# Hi, I'm Searge <img src="images/vulcan.webp" style="display: inline-block; margin: 0; height: 2rem" alt="Vulcan salute" />

## DevOps Engineer at [Smile Ukraine](https://smile-ukraine.com/en)

[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)
<a rel="me" href="https://hachyderm.io/@Searge">![@Searge@hachyderm.io](https://img.shields.io/badge/-@Searge-%232B90D9?logo=mastodon&logoColor=white)</a>

```python
# %%
"""Creating a class for keeping track of knowledge."""
import json
from dataclasses import asdict, make_dataclass

from rich import print

person = make_dataclass(
    "Person",
    [
        ("nick", str),
        ("name", str),
        ("pipelines", list[str]),
        ("web_services", list[str]),
        ("languages", list[str]),
        ("databases", list[str]),
        ("misc", list[str]),
        ("ongoing", list[str]),
    ],
    namespace={"to_json": lambda self: json.dumps(asdict(self), indent=4)},
)

# %%
# @title Initializing classes and creating lists
if __name__ == "__main__":
    pipelines    = ['GitLab Ci', 'GitHub Actions', 'AWS CodePipeline', 'Jenkins']
    web_services = ['nginx', 'apache', 'varnish', 'fastly', 'elastic', 'solr']
    languages    = ['YAML', 'Bash', 'Python', 'JS', 'Web']
    databases    = ['SQLite', 'PostgreSQL', 'Percona', 'DynamoDB', 'Redis']
    misc         = ['Ansible', 'Linux', 'LXC', 'Docker', 'Terraform', 'AWS']
    ongoing      = ['LPIC', 'Full Stack Web', 'AWS']

    me = person('@Searge', 'Sergij Boremchuk',
                pipelines, web_services, languages, databases, misc, ongoing)

    print(me.to_json())

# %%

```

<sub>Thanks @rednafi for idea of script :wink:</sub>

### Statistics

[Skyline for 2021](https://skyline.github.com/Searge/2021)

![Visitors](https://komarev.com/ghpvc/?username=searge&label=Profile%20views&color=0e75b6&style=flat) 
<!--START_SECTION:waka-->
**I'm an Early 🐤** 

```text
🌞 Morning                2533 commits        ███████░░░░░░░░░░░░░░░░░░   26.96 % 
🌆 Daytime                3959 commits        ███████████░░░░░░░░░░░░░░   42.14 % 
🌃 Evening                2548 commits        ███████░░░░░░░░░░░░░░░░░░   27.12 % 
🌙 Night                  355 commits         █░░░░░░░░░░░░░░░░░░░░░░░░   03.78 % 
```


📊 **This Week I Spent My Time On** 

```text
🕑︎ Time Zone: Europe/Kyiv

💬 Programming Languages: 
Markdown                 7 hrs 3 mins        ████████████████░░░░░░░░░   63.70 % 
Other                    2 hrs 34 mins       ██████░░░░░░░░░░░░░░░░░░░   23.17 % 
sh                       49 mins             ██░░░░░░░░░░░░░░░░░░░░░░░   07.52 % 
Python                   23 mins             █░░░░░░░░░░░░░░░░░░░░░░░░   03.48 % 
Bash                     13 mins             ░░░░░░░░░░░░░░░░░░░░░░░░░   01.98 % 

🔥 Editors: 
Obsidian                 7 hrs 40 mins       █████████████████░░░░░░░░   69.26 % 
Codex Vscode             2 hrs 29 mins       ██████░░░░░░░░░░░░░░░░░░░   22.48 % 
Zsh                      54 mins             ██░░░░░░░░░░░░░░░░░░░░░░░   08.26 % 

💻 Operating System: 
Mac                      11 hrs 4 mins       █████████████████████████   100.00 % 
```

🤖 **AI Coding This Week** 

```text
⏱ AI Coding Time: 5 hrs 41 mins (51.35%)

✍️ 155 lines written by AI, 17 lines written by hand (90.12% AI-written)

🔤 1,376,697 Input Tokens, 276,078 Output Tokens

💵 $78.11 Estimated AI Cost This Week

🧠 8 AI Sessions, 61 AI Prompts

GPT                      158 lines           █████████████████████████   100.00 % 

🔎 AI Coding Insights:
🤖 AI-Driven — 90.12% of written lines came from AI
📄 Detailed Prompter — average 552 characters per prompt
🔁 Iterative Prompter — average 8 prompts per session
🚀 High AI Trust — 10.73% of changed lines were hand-edited
```


 Last Updated on 27/12/2026 05:58:41 UTC
<!--END_SECTION:waka-->

![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=14,21&height=82&section=footer)
