Breakout boxes can be used in the OpenNebula documentation to highlight things in the documentation that you want to draw the user's attention to. The `alert.html` shortcode creates a container for the alert text with colors and borders that make it stand out from the rest of the page. 

To invoke the alert shortcode use the following syntax:

```
{{< alert title="Title" type="info" >}}
Alert text goes here!
{{< /alert >}}
```

## Alert types

Alerts can be used for various reasons, summarized in the table below:

| Type           | Reason |
|----------------|--------|
| Information    | Bring the user's attention to important or useful information. |
| Tip            | Inform the user of best practices or optional choices that might be helpful. |
| Warning        | Warn the user about potentially risky actions that could result in bad consequences such as data loss or unrecoverable conditions. |

## Alert styles

To help distinguish different types of alert, several options are available for the `type` field, which apply styles accordingly:

| Type | |
|--------------|--|
| `info` | <img width="90%" alt="image" src="https://github.com/user-attachments/assets/90aad2f9-f3b8-4fa2-9c2b-f0f6dc0f3bec" /> |
| `tip` | <img width="90%" alt="image" src="https://github.com/user-attachments/assets/7931b2eb-413a-4ef6-8193-5df3b64db8c2" /> |
| `warning` | <img width="90%" alt="image" src="https://github.com/user-attachments/assets/69b62e2a-3b87-4bfd-8286-6b8ddd738bf5" /> |
| `danger` | <img width="90%" alt="image" src="https://github.com/user-attachments/assets/d119b934-fc84-409b-abcc-4fbf59056c80" /> |

