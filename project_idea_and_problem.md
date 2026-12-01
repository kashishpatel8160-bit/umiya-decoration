# Umiya Decoration 

## Description
- Muje ek web app banani hai jiska name "Umiya Decoration" hai Hm Short me usko "UD" bulayenge. Ye app event manager ko apna work manage krne me help krega. Jese ki Uska kitna stock hai, kitane Order aye hai usme kitana Matrial kaha ja raha hai uski data hume is web me dikhana hai, muje isme clender add karna hai jisame order ke date add ho, our abhi ke liye data base me se ek user login kar denge 


## Pages
- Login 
- Material CRUD
- Calender
- Order Management

## Flow
- Ham Database me ek manual entry krenge, woh db ke email or password us client ke sath share krenge
- Client us credentials se login krega
- Woh apne sare materials manually add krega
- Jabh bhi usko koi order milega woh order management me ja kr order select krne jayega, us time pe agr us order ki date koi existing order ki date se overlap kr rhi h toh usko woh warning show kr dega, aur ek aur chiz agr date overlap kr rhi h and new order ke liye jobhi material required h agr us date pe utna material enough na ho stock me to ek aur warning dikha denge.
- next page hamare pass calender ka h, jisme usko date ke upr pill icon me dikh jayega ki is date pe orde liya hua h.

## Notes
- me is project ko multi-tenant bnana chhahta hu, but abhi ke liye ham organization like "Umiya Decoration", future me "Maruti Decoration" esa kuch aaye to ham db se entry krke uska ek user bna denge