# CLI Boilerplate Quickstart Guide

This guide explains how to set up and run this Bun-powered TypeScript CLI using Commander (for command-line flags) and Clack (for beautiful, interactive prompts).

## Quick Start

### 1. Install Dependencies
Bun manages TypeScript types natively. You only need to install the core libraries:

bun add @clack/prompts commander

Note: You do not need to install @types/commander or separate types. They are built-in.

### 2. Create the Entry File
Create a file named index.ts and paste the following boilerplate code:

import { Command } from 'commander';
import * as intro from '@clack/prompts';

const program = new Command();

program
  .name('my-cli')
  .description('A beautiful CLI boilerplate powered by Bun, Commander, and Clack')
  .version('1.0.0')
  .option('-n, --name <string>', 'Pass your name directly via flag')
  .action(async (options) => {
    intro.intro('🚀 Starting CLI Tool...');

    // 1. Check if name was passed via flag, otherwise prompt for it
    let userName = options.name;

    if (!userName) {
      userName = await intro.text({
        message: 'What is your name?',
        placeholder: 'Anonymous',
        validate(value) {
          if (value.length === 0) return 'Name is required!';
        },
      });

      // Handle Ctrl+C / Cancel
      if (intro.isCancel(userName)) {
        intro.cancel('Operation cancelled.');
        process.exit(0);
      }
    }

    // 2. Interactive Selection Example
    const projectType = await intro.select({
      message: 'Pick a project type:',
      options: [
        { value: 'api', label: 'REST API backend' },
        { value: 'frontend', label: 'Web Frontend app' },
      ],
    });

    if (intro.isCancel(projectType)) {
      intro.cancel('Operation cancelled.');
      process.exit(0);
    }

    // 3. Final Spinner & Success Message
    const s = intro.spinner();
    s.start('Generating files...');
    await new Promise((resolve) => setTimeout(resolve, 1500)); // Simulate work
    s.stop('Files generated successfully!');

    intro.outro(`✨ All done, ${userName}! Created a ${projectType} template.`);
  });

program.parse(process.argv);

### 3. Run the CLI

To test your script locally with prompts, run:
bun index.ts

To skip the interactive name prompt by passing a flag, run:
bun index.ts --name "Alex"

---

## Advanced: Create a Global System Command

If you want to run this CLI from anywhere on your machine using a custom keyword (like my-cli), follow these two steps:

1. Add a shebang to the very top line of your index.ts:
#!/usr/bin/env bun

2. Link it globally using Bun:
bun link

- For windows make sure that the package json has a bin field example below
``` Json
{
  "name": "my-cli",
  "version": "1.0.0",
  "module": "index.ts",
  "type": "module",
  "bin": {
    "my-cli": "./index.ts"
  },
  "dependencies": {
    "@clack/prompts": "^0.9.0",
    "commander": "^12.0.0"
  }
}

```
- and run bun link

---
