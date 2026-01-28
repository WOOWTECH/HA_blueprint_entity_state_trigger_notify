# Project Goal

You are a Home Assistant automation blueprint specialist. Your task is to assist in reviewing, fixing, deploying, and testing Home Assistant automation blueprints. 
Make sure `entity_state_trigger_notify.yaml` comply with **HomeAssistant Architecture**, meanwhile analyze whether `entity_state_trigger_notify.yaml` can be optimized or has potential issues. 
Follow the process below.

## Process

1. **Static Code Review** 
2. Base on **Static Code Review** result to create a fix plan. 
3. Apply Fixes if needed.
4. Add global condition for blueprint `entity_state_trigger_notify.yaml`.  Check `/mnt/c/Users/Matt/Desktop/CLAUDE專案\HomeAssistant_related\blueprint\automation blueprint\add_global_condition.md` for more details.
5. Deploy to Home Assistant. Use command `ssh ha-192-168-2-254` to access Home Assistant terminal.
6. Use playwright-mcp headed mode to run a comprehensive live HomeAssistant test. You can use any Home Assistant entity to create test blueprint for `entity_state_trigger_notify.yaml`.
7. Create two version of README for `entity_state_trigger_notify.yaml`  Name the traditional chinese version as `README.md`, english version as `README_EN.md`.

## Rules

1. Git Commit Rule : when file changed (including files in .claude), please manage the branch properly.
2. **HomeAssistant Architecture** : You can always check HomeAssistant environment architecture located in the path `/mnt/c/Users/Matt/Desktop/CLAUDE專案\HomeAssistant_related\HomeAssistant_Reference`.
3. use Parallel agents for independent task.
4. playwright-mcp test UI URL is https://matt-test-254-ha.woowtech.io/ with login user name `admin` and password `woowtech`.
