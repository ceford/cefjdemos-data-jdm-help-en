<!--
{
  "source": "https://guide.joomla.org/help-pages-references/workflows/workflow-editor",
  "title": "Workflow Editor",
  "description": "",
  "author": ""
}
-->

## Description

The Workflow Editor shows a workflow as a diagram. The stages are boxes, and the transitions are the lines between them. You can add, edit, move and remove stages and transitions in the diagram, instead of in the separate lists.

### Tutorials

* [Publishing Workflow](jdocmanual?article=user/workflows/workflow).
* [Workflow Scenarios](jdocmanual?article=user/workflows/workflow-scenarios).

### Related Help Pages

* [Workflows](jdocmanual?article=help/workflows/workflows).
* [Stages](jdocmanual?article=help/workflows/stages-basic-workflow).
* [Transitions](jdocmanual?article=help/workflows/transitions-basic-workflow).

## How To Access

- Enable Workflows in **Content → Articles → Options → Integration Tab** from
  the Administrator menu. Then...
- Select **Content → Workflows** in the Administrator menu.
- Select the button in the **Graph** column of the workflow.

## Screenshot

![workflow editor with three stages and three transitions](../../../en/images/workflows/workflow-editor/01-workflow-editor.png)

## The Diagram

Above the diagram you see the name of the workflow, whether it is enabled, and the number of stages and transitions.

- **Stage** A box with the name of the stage and its status: Enabled or Disabled. The stage for new items is marked with Default.
- **Transition** A line with an arrow from the current stage to the target stage. The name of the transition is on the line. A disabled transition has a dashed line.
- **From Any** This purple box is not a stage. Lines from this box are transitions that can be used in every stage.

## Add a Stage

1. Select **Add Stage**.
2. Fill in the form and select **Save & Close**.
3. Drag the new stage to the right place.

## Add a Transition

You can do this in two ways:

- Point to an enabled stage. Green dots appear at its edge. Drag from a dot to another enabled stage. The form opens with both stages already filled in.
- Select **Add Transition** and choose the **Current Stage** and the **Target Stage** in the form. Choose **All** as the current stage for a transition from any stage.

Fill in the rest of the form and select **Save & Close**. In the form you also set what the transition does and who can use it.

## Edit or Remove a Stage or Transition

Point to the stage or the name of the transition and select the button with the three dots. Then choose to edit or remove it.

![menu of a stage with the options Edit Stage and Remove Stage](../../../en/images/workflows/workflow-editor/02-workflow-editor-menu.png)

- The default stage can't be removed. Make another stage the default first.
- A stage with transitions can't be removed. Remove its transitions first.
- Removed stages and transitions go to the trash and are no longer shown in the diagram. To restore or permanently delete them, open the list of stages or transitions, select **Filter Options** and choose the status **Trashed**.

## Arrange the Diagram

- **Move a stage** Drag the stage. The new position is saved automatically after a few seconds. Wait for the message **All changes saved.** at the top right before you close the editor.
- **Move the view** Drag the background, or drag in the small overview at the bottom left.
- **Zoom** Use the plus and minus buttons at the bottom right. The button below them, **Fit View**, shows the whole diagram.
- **Overview** Select the button at the overview to hide or show it.

The positions only change how the diagram looks, not how the workflow works.

## View the Diagram in an Article

Authors and editors can also see the diagram, without being able to change the workflow. Open an article in the Administrator or on the site, and select **Graph View** next to **Workflow Stage**. The diagram shows where the article can go next.

## Toolbar

- **Close** Goes back to the list of workflows.
- **Help** Opens this help page.
- **Shortcuts** Shows the keyboard shortcuts.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| Alt + N | Add a stage |
| Alt + M | Add a transition |
| Tab | Go to the next group: buttons, stages, transitions |
| Arrow keys | Go to the next or previous item in the group |
| Enter or Space | Select the stage or transition and open its menu |
| E | Edit the selected stage or transition |
| Delete or Backspace | Remove the selected stage or transition |
| Shift + arrow keys | Move the selected stage. If nothing is selected: move the view |
| Escape | Clear the selection |
| `+` or `=` | Zoom in |
| `-` or `_` | Zoom out |
| F | Fit the whole diagram in the view |

## Tips

- What you can do depends on your permissions. If you can't create items in the workflow, the buttons **Add Stage** and **Add Transition** are not shown.
- The editor is available from Joomla 6.1.
