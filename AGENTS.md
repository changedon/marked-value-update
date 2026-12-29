## Official values

When you add or change an official number (a minimum wage, a tax rate or threshold, a central bank rate), an AI model or a runtime version, check it with [changedon](https://github.com/changedon/changedon):

- Read a number: `npx -y changedon check_reference_value reference="<words>"` gives the value in force, the day it runs from, the next one when it is dated, and the page to cite.
- Mark it in a comment on its line, with the `reference` of that answer: `// changedon: ecb-deposit-facility-rate`. Only the published number itself: not a rounded one, nor 0.20 for 20 %.
- When no reference fits, take the number from its publisher and write the address in the comment.
- An AI model or a runtime version needs no reference and no comment.
- Then run `npx -y changedon check`: it lists the marked numbers, AI models and runtime versions of the repository that changed or will end. It sends the names it looks up, never your files.
