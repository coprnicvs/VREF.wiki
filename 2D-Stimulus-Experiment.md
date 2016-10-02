# How to build a simple 2D stimulus

## Setup a 2D Project
1. Create a new Unity Project and select 2D as project type! Do not Click Ok!
2. Also select the 2D asset package using *Add Asset Packages* assistent.
3. Click OK.

## Setup your Stimulus
When the project has been loaded we do the following.

1. Create a Sript with the Name Circle.cs with the following content.

```cs
using UnityEngine;
using System.Collections;

[RequireComponent(typeof(Rigidbody2D), typeof(CircleCollider2D))]
public class Circle : MonoBehaviour {

	Rigidbody2D rb;

	void Start () {
		rb = GetComponent<Rigidbody2D>();
	}
	
	void OnCollisionEnter2D (Collision2D col)
	{
		var contact = col.contacts[0];

		Debug.DrawRay(contact.point, contact.normal, Color.green, 3f);

		rb.AddForce(contact.normal * 100, ForceMode2D.Impulse);
	}
	
}

```