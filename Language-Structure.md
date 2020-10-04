# Langauge Design


```
fig a {  
    y <- x^2 + x + 2;  
    x <- -10 to 10 [attr list]  
    z <- sin(x);  
    y <- func x z [attr list]; // redundant  
    z <- func x [attr list];  
  
    subplot b {  
    
    }  
}
```
