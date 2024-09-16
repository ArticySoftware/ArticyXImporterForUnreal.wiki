In *articy:draft*, you can design complex flows to create branching dialogues, menu systems, AI behavior, and more. These flows consist of nodes, connections, and scripts, enabling you to craft dynamic, interactive systems. Once you've created these flows, you can traverse them inside Unreal Engine using the `ArticyFlowPlayer` component.

#### Basic Introduction to Flow Traversal

Before diving into how the `ArticyFlowPlayer` works, let’s clarify some key terms:

- **Nodes:** Building blocks of flows in *articy:draft*, such as `FlowFragment`, `DialogueFragment`, `Hub`, etc.
- **Pins:** Points of connection on flow nodes. `InputPins` are on the left side of the node, and `OutputPins` are on the right.
- **Connections:** Links between nodes, created from an `OutputPin` to an `InputPin`.
- **Scripts:** Custom logic that runs at specific points during flow traversal. These scripts can manipulate traversal behavior and control conditions or instructions.

Flow traversal is the process of moving through nodes, following connections, and executing scripts. In Unreal, the `ArticyFlowPlayer` automates this process.

#### Setting up the ArticyFlowPlayer

**In Blueprint:**
1. Add an `ArticyFlowPlayer` component to an actor by selecting your actor and clicking **Add Component** in the Details panel. Search for `ArticyFlowPlayer` and add it to your actor.
2. In the **Details** panel, you can set the properties for the `ArticyFlowPlayer`, such as the start node and the types of nodes it should pause on.
   
**In C++:**

You can attach the `ArticyFlowPlayer` component to an actor programmatically as follows:

```cpp
UArticyFlowPlayer* FlowPlayer = NewObject<UArticyFlowPlayer>(this);
FlowPlayer->RegisterComponent();
```

Once attached, the `ArticyFlowPlayer` will traverse the flow based on the nodes, connections, and scripts defined in *articy:draft*.

#### Pausing at Specific Nodes

You may want the `ArticyFlowPlayer` to pause on specific node types, such as `DialogueFragment`, to handle events like dialogues. You can configure this by using the `PauseOn` property to specify the node types the player should pause on.

**In Blueprint:**
1. Select your actor with the `ArticyFlowPlayer` component.
2. In the **Details** panel, look for the `PauseOn` property and set the types of nodes to pause on, such as `DialogueFragment`, `FlowFragment`, etc.

**In C++:**

You can configure this in code by setting the `PauseOn` property:

```cpp
FlowPlayer->SetPauseOn(EArticyPausableType::DialogueFragment);
```

This tells the `ArticyFlowPlayer` to pause when it encounters `DialogueFragment` nodes during traversal.

#### Handling Pauses with Delegates

The `ArticyFlowPlayer` uses delegates to notify you when it pauses at specific nodes or when new branches are available for traversal.

**In Blueprint:**
1. Open your actor's **Event Graph**.
2. Right-click and search for **OnPlayerPaused** and **OnBranchesUpdated**. These events are automatically available from the `ArticyFlowPlayer`.
3. Add logic to handle the pause event (e.g., updating UI with dialogue text) or the branches update event (e.g., showing choices to the player).

**In C++:**

You can bind functions to the `OnPlayerPaused` and `OnBranchesUpdated` delegates as follows:

```cpp
FlowPlayer->OnPlayerPaused.AddDynamic(this, &MyClass::HandleFlowPaused);
FlowPlayer->OnBranchesUpdated.AddDynamic(this, &MyClass::HandleBranchesUpdated);
```

The `HandleFlowPaused` method will be called when the flow player pauses at a node:

```cpp
void MyClass::HandleFlowPaused(TScriptInterface<IArticyFlowObject> PausedOn)
{
    if (PausedOn.GetObject()->IsA(UDialogueFragment::StaticClass()))
    {
        UDialogueFragment* Dialogue = Cast<UDialogueFragment>(PausedOn.GetObject());
        if (Dialogue)
        {
            // Display dialogue text in your UI
            UE_LOG(LogTemp, Warning, TEXT("Dialogue Text: %s"), *Dialogue->Text.ToString());
        }
    }
}
```

#### Handling Branches

When the flow player pauses, it gathers all the possible branches (i.e., paths) from the current node. You can handle these branches to display options to the player or make decisions in your game.

**In Blueprint:**
1. In the **Event Graph**, use the **OnBranchesUpdated** event.
2. Add logic to handle branches, such as showing dialogue options or making gameplay choices.
   
**In C++:**

Here’s how to handle branches in C++:

```cpp
void MyClass::HandleBranchesUpdated(const TArray<FArticyBranch>& Branches)
{
    for (const FArticyBranch& Branch : Branches)
    {
        if (Branch.bIsValid)
        {
            TScriptInterface<IArticyFlowObject> Target = Branch.GetTarget();
            if (Target)
            {
                UE_LOG(LogTemp, Warning, TEXT("Branch Target: %s"), *Target->GetDisplayName().ToString());
            }
        }
    }
}
```

Once you have the branches, you can continue the flow traversal using the selected branch:

**In Blueprint:**
- Use the **PlayBranch** function to pass the selected branch and resume the flow.

**In C++:**

```cpp
FlowPlayer->PlayBranch(Branches[SelectedBranchIndex]);
```

#### Playing the Flow

After the flow player pauses, it waits for you to call the `Play` method to continue traversal. You can call `Play` with the index of the selected branch.

**In Blueprint:**
- Use the **Play** function and pass the index of the selected branch to continue the flow.

**In C++:**

```cpp
FlowPlayer->Play(SelectedBranchIndex);
```

#### FlowPlayer and Scripting

The `ArticyFlowPlayer` automatically evaluates scripts attached to nodes or pins during traversal. These scripts can modify global variables, call functions, or evaluate conditions. You don’t need to manually execute scripts — the flow player handles this, but you can access global variables and methods if needed.

**In Blueprint:**
1. Expand the **Variable Default Values** section of the `ArticyFlowPlayer` in the **Details** panel to view or modify global variables.

**In C++:**

You can access global variables like this:

```cpp
UArticyGlobalVariables* GlobalVars = FlowPlayer->GetGVs();
if (GlobalVars)
{
    GlobalVars->SetBoolVariable("SomeVariable", true);
}
```

The `ArticyFlowPlayer` in Unreal Engine makes it easy to traverse and interact with flows from *articy:draft*. By pausing at key nodes and using delegates in C++ or events in Blueprints, you can control how your game handles dialogues, choices, and other flow-based interactions. With built-in support for scripting and global variables, the `ArticyFlowPlayer` simplifies managing complex branching flows and dynamic game narratives.
