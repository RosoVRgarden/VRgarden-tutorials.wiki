# VRgarden tutorials: climbable

## 1. Introduction
There are many ways of doing interaction with objects and the easiest is through the Direct Interactor (hand) and the Interactable (object) through the event system (select, hover, …). Sometimes, you want to use the joystick to do a specific interaction. It’s not recommended as it is confusing the user between the immersive interaction (diegetic) and the joystick interaction (non diegetic - the controllers are not in the scene, they are outside). However, for professional applications, it can be useful. Here are some information about the names of the controllers parts and how they can be used in Unity with minimal programming. 

|Input Feature | Feature | Vive | Oculus | Unity (default)|
| ------------ | ------- | ---- | ------ | -------------- |
|trigger| Button / Axis	 | Trigger | Trigger	| I / Activate|
|grip	|Button / Axis	|Grip	|Grip	|I/ Select|
|primary Button	|Button	|System button	|Primary (X/A)|
|secondary Button|	Button	|n/a	|Alternative (Y/B)|
|gripButton |Button	|Grip Press	|Grip Press|
|triggerButton	|Button	|Trigger Press	|Trigger Press|
|primary2DAxisClick	|Button	|Trackpad-Press	|Joystick-Press	|I/ Scale Toggle|
|primary2DAxisTouch	|Axis	|Trackpad-Touch	|Joystick-Touch	|L/ Move|

Note: I stands for XRI Interaction and L is stands for XRI Locomotion

<p align="left"><img src="images/htcvive.png"/></p>

## 2. Coding Overview

**Button action (true / false)**

```C#
public InputActionReference toggleReference = null;

private void Awake(){
	toggleReference.action.started += Toggle;
}

private void Toggle(InputAction.CallbackContext context){
	action
}
```	

**Analog action (value)**

```C#
public InputActionReference analogData = null;

void Update()
	float value = analogData.action.ReadValue<float>();
```

## 3. Example: ToggleObject (Button)

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine. InputSystem;
	
public class ToggleObjectExample: MonoBehaviour
{
	public InputActionReference toggleReference = null;

	private void Awake(){
		toggleReference.action.started += Toggle;
	}

	private void OnDestroy (){
		toggleReference.action.started -= Toggle;
	}

	private void Toggle(InputAction.CallbackContext context) {
			bool isActive = !gameObject.activeSelf;
			gameObject.SetActive(isActive);

	}
}
```

## 4. Example: ColorObject (Analog)

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;

public class ColorObject : MonoBehaviour
{

    public InputActionReference colorReference = null;
    private MeshRenderer meshRenderer = null;

    void Awake()
    {
        meshRenderer = GetComponent<MeshRenderer>();
    }

    void Update()
    {
        float value = colorReference.action.ReadValue<float>();
        UpdateColor(value);
    }

    void UpdateColor(float value)
    {
        meshRenderer.material.color = new Color(value, value, value);
    }
}
```
