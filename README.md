# Ex06-Redirecting-the-Scene

## Aim:
To Redirecting the scene in the unity engine.



## Algorithm:

Step 1 :

To open the unity engine.

Step 2 :

Create a new 3D project.

Step 3 :

Create plane and name it as ground and create cube and name it as player.

Step 4 :

Add WinText in Hierarchy.

Step 5 :

Create a C# Script and name it as playercontroller and add the script to player.

Step 6 :

Use the R button to change the level 2

Step 7 :

## Program:

Name : Vasanth P
Register Number : 21222430295

```

using System.ComponentModel;
using System.Net.NetworkInformation;
using System.Runtime.CompilerServices;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Movement : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    Rigidbody rb;
    public GameObject WinText;


    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    // Update is called once per frame
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.R))
        {
            SceneManager.LoadScene("Level2");
        }
    }
    private void OnTriggerEnter(Collider other)
    {
        if(other.gameObject.tag == "Cube")
        {
            Destroy(other.gameObject);
            WinText.SetActive(true);
        }
    }
}


```

## Output:
<img width="1047" height="527" alt="image" src="https://github.com/user-attachments/assets/6f5a5373-9a3e-4ddb-8ea5-dbe8ca4bf81d" />



## Result:

The above C# coding is successfully redirecting the scene in the unity engine.


