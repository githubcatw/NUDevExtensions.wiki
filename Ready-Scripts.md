# Ready Scripts

Ready-to-use scripts which show the extensions' features.

## Script 1 - testEngine

```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using NUDevExtensions;

public class Test : MonoBehaviour {

	// Use this for initialization
	void Start () {
        testEngine te = new testEngine();
        te.test();
    }
	
	// Update is called once per frame
	void Update () {
		
	}
}
```