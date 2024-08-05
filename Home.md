# Swing Wizard Library

Welcome to the Swing Wizard Library Wiki! This library provides an easy way to create multi-step wizards in Java Swing applications. It leverages the state pattern to manage the transitions and behaviors associated with each step in the wizard.

## Table of Contents

1. [Introduction](#introduction)
2. [Getting Started](#getting-started)
   - [Setup](#setup)
   - [Basic Usage](#basic-usage)
3. [Creating a Wizard](#creating-a-wizard)
   - [Step 1: Define Wizard States](#step-1-define-wizard-states)
   - [Step 2: Create Panels for Each Step](#step-2-create-panels-for-each-step)
   - [Step 3: Create the Wizard Content Panel](#step-3-create-the-wizard-content-panel)
   - [Step 4: Implement the Wizard State Machine](#step-4-implement-the-wizard-state-machine)
   - [Step 5: Create the Wizard Panel](#step-5-create-the-wizard-panel)
4. [Understanding the State Pattern](#understanding-the-state-pattern)
5. [Example Project](#example-project)
6. [FAQ](#faq)
7. [Contributing](#contributing)
8. [License](#license)

## Introduction

The Swing Wizard Library simplifies the creation of wizards in Java Swing applications. A wizard typically guides users through a series of steps to complete a task. This library uses the state pattern to manage the steps and transitions.

## Getting Started

### Setup

To use the Swing Wizard library, include the JAR file in your project's build path.

### Basic Usage

Import the required packages:
```java
import io.github.astrapi69.swing.wizard.*;
import javax.swing.*;
```
## Creating a Wizard
### Step 1: Define Wizard States
Create an enumeration that defines the different states of your wizard. Each state corresponds to a step in the wizard.

```java
package io.github.astrapi69.swing.wizard;

import io.github.astrapi69.design.pattern.state.wizard.BaseWizardState;
import io.github.astrapi69.design.pattern.state.wizard.BaseWizardStateMachine;

public enum CustomState implements BaseWizardState<BaseWizardStateMachine> {
    FIRST, SECOND, THIRD, CANCELED, FINISHED;

    @Override
    public void goNext(BaseWizardStateMachine stateMachine) {
        // Define the transition logic between states
    }

    @Override
    public void goPrevious(BaseWizardStateMachine stateMachine) {
        // Define the transition logic between states
    }

    @Override
    public String getName() {
        return name();
    }
}
```
### Step 2: Create Panels for Each Step
Create a JPanel for each step in the wizard.

```java
package io.github.astrapi69.swing.wizard;

import javax.swing.*;

public class FirstStepPanel extends JPanel {
    private static final long serialVersionUID = 1L;

    public FirstStepPanel() {
        add(new JLabel("First step label"));
    }
}

public class SecondStepPanel extends JPanel {
    private static final long serialVersionUID = 1L;

    public SecondStepPanel() {
        add(new JLabel("Second step label"));
    }
}

public class ThirdStepPanel extends JPanel {
    private static final long serialVersionUID = 1L;

    public ThirdStepPanel() {
        add(new JLabel("Third step label"));
    }
}
```
### Step 3: Create the Wizard Content Panel
The WizardContentPanel manages the different step panels using a CardLayout.

```java
package io.github.astrapi69.swing.wizard;

import io.github.astrapi69.swing.base.BaseCardLayoutPanel;

public class WizardContentPanel extends BaseCardLayoutPanel<Object> {
    private static final long serialVersionUID = 1L;

    public WizardContentPanel() {
        onInitializeComponents();
    }

    @Override
    protected void onInitializeComponents() {
        add(new FirstStepPanel(), CustomState.FIRST.getName());
        add(new SecondStepPanel(), CustomState.SECOND.getName());
        add(new ThirdStepPanel(), CustomState.THIRD.getName());
    }
}
```
### Step 4: Implement the Wizard State Machine
Create a class that manages the state transitions of the wizard using the state pattern.

```java
package io.github.astrapi69.swing.wizard;

import io.github.astrapi69.design.pattern.state.wizard.BaseWizardState;
import io.github.astrapi69.design.pattern.state.wizard.IWizardStateMachine;
import lombok.*;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@ToString
@EqualsAndHashCode
public class WizardStateMachine implements IWizardStateMachine<BaseWizardState<WizardStateMachine>> {
    private BaseWizardState<WizardStateMachine> currentState;

    @Override
    public void next() {
        currentState.goNext(this);
    }

    @Override
    public void previous() {
        currentState.goPrevious(this);
    }
}
```
### Step 5: Create the Wizard Panel
Create the main wizard panel that integrates the content panel and navigation controls.

```java
package io.github.astrapi69.swing.wizard;

import java.awt.BorderLayout;
import javax.swing.JFrame;
import io.github.astrapi69.design.pattern.state.wizard.BaseWizardStateMachine;
import io.github.astrapi69.model.BaseModel;
import io.github.astrapi69.model.api.IModel;
import io.github.astrapi69.swing.base.BasePanel;

public class WizardPanel extends BasePanel<BaseWizardStateMachine> {
    private static final long serialVersionUID = 1L;
    private NavigationPanel<Void> navigationPanel;
    private WizardContentPanel wizardContentPanel;

    public WizardPanel() {
        this(BaseModel.of(BaseWizardStateMachine.builder().currentState(CustomState.FIRST).build()));
    }

    public WizardPanel(IModel<BaseWizardStateMachine> model) {
        super(model);
    }

    public static void main(String[] args) {
        JFrame frame = new JFrame();
        WizardPanel wizardPanel = new WizardPanel();

        frame.setTitle("Simple Wizard");
        frame.setContentPane(wizardPanel);
        frame.setSize(600, 600);
        frame.setVisible(true);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    }

    @Override
    protected void onInitializeComponents() {
        super.onInitializeComponents();
        wizardContentPanel = newWizardContentPanel();
        navigationPanel = newNavigationPanel();
    }

    @Override
    protected void onInitializeLayout() {
        super.onInitializeLayout();
        setLayout(new BorderLayout());
        add(wizardContentPanel, BorderLayout.CENTER);
        add(navigationPanel, BorderLayout.SOUTH);
    }

    protected NavigationPanel<Void> newNavigationPanel() {
        return new NavigationPanel<Void>() {
            private static final long serialVersionUID = 1L;

            @Override
            protected void onCancel() {
                WizardPanel.this.onCancel();
            }

            @Override
            protected void onFinish() {
                WizardPanel.this.onFinish();
            }

            @Override
            protected void onNext() {
                WizardPanel.this.onNext();
            }

            @Override
            protected void onPrevious() {
                WizardPanel.this.onPrevious();
            }
        };
    }

    protected WizardContentPanel newWizardContentPanel() {
        return new WizardContentPanel();
    }

    protected void onNext() {
        getModelObject().next();
        updateButtonState();
        showCurrentStep();
    }

    protected void onPrevious() {
        getModelObject().previous();
        updateButtonState();
        showCurrentStep();
    }

    protected void onCancel() {
        System.exit(0);
    }

    protected void onFinish() {
        System.exit(0);
    }

    private void showCurrentStep() {
        String name = getModelObject().getCurrentState().getName();
        CardLayout cardLayout = wizardContentPanel.getCardLayout();
        cardLayout.show(wizardContentPanel, name);
    }

    private void updateButtonState() {
        navigationPanel.getBtnPrevious().setEnabled(getModelObject().getCurrentState().hasPrevious());
        navigationPanel.getBtnNext().setEnabled(getModelObject().getCurrentState().hasNext());
    }
}
```

## Understanding the State Pattern
The state pattern is a behavioral design pattern that allows an object to change its behavior when its internal state changes. In this context, the wizard's steps and their transitions are managed using the state pattern.

State Interface (BaseWizardState): This interface defines the behavior for each state.
Concrete States (CustomState): Each enum value represents a concrete state, implementing the behavior defined in the state interface.
Context (WizardStateMachine): This class maintains an instance of a concrete state and delegates state-specific behavior to the current state object.
### Example Project
For a complete example project, refer to the example directory in the repository.

### FAQ
Q: How do I add a new step to the wizard?
A: Define a new state in the CustomState enum, create a new panel for the step, and add the panel to the WizardContentPanel.

Q: How do I customize the navigation buttons?
A: Override the newNavigationPanel method in the WizardPanel class to customize the navigation panel.

### Contributing
Contributions are welcome! Please read the [contributing guidelines](https://github.com/astrapi69/swing-wizard/blob/master/.github/CONTRIBUTING.md) for more information.

### License
This project is licensed under the MIT License. See the [LICENSE](https://github.com/astrapi69/swing-wizard/blob/master/LICENSE) file for details.