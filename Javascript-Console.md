Chromebooks typically have no easy way to access javascript console to help with developing online content.  This can be mitigated if you add a javascript console explicitly to your main web page

**<script src="https://summitps.zaptech.org/inline-console.min.js"></script>**

```
<!doctype html> 
<html lang="en"> 
<head> 
	<meta charset="UTF-8" />
    <title>Phaser - Making your first game, part 9</title>
    <script src="https://summitps.zaptech.org/inline-console.min.js"></script>
    <script src="//cdn.jsdelivr.net/phaser/2.2.2/phaser.min.js"></script>
    <style type="text/css">
        body {
            margin: 0;
        }
    </style>
</head>
```

![test]( https://summitps.zaptech.org/201911_phaser/javascript_console.png)

Related
* Githib: [Contention](https://github.com/contention/inline-console), an inline include to enable javascript console by default to a webpage source code.
