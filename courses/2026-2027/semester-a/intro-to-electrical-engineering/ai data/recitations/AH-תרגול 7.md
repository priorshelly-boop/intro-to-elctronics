# תמלול: AH-תרגול 7
מקור: `raw/recitations/AH-תרגול 7.pdf` (47 שקפים מוקלדים, אדיר חזן). תמלול נאמן מקריאה חזותית של השקפים, בלי תיקון והשלמה. `[לא קריא]` = לא נקרא. תיאורי ציורים בסוגריים מרובעים. מספור לפי מספר השקף בכותרת.

## שקף 1
מבוא להנדסת חשמל 361.1.1021. תרגול #7. תשפ"ז סמ' א' (2026/7). אדיר חזן. נושאים: מעגלים מסדר I: • המשך מעגלי מיתוג • תופעות מעבר והמצב המתמיד. • ZIR, ו-ZSR. • מבוא לתורת המערכות.

## שקף 2 - תזכורת: רכיבי LTI
| סלילים (משרנים) LTI Inductors | קבלים LTI Capacitors | נגדים LTI Resistors |
|---|---|---|
| $v_L=\frac{d\phi}{dt}$; $\phi(t)=L\,i(t)$ | $i_c=\frac{dq}{dt}$; $q(t)=C\,v(t)$ | $G=R^{-1}$ |
| $v(t)=L\frac{di}{dt}$ | $v(t)=v(t_0)+\frac1C\int_{t_0}^ti(t')dt'$ | $v(t)=R\,i(t)$ |
| $i(t)=i(t_0)+\frac1L\int_{t_0}^tv(t')dt'$ | $i(t)=C\frac{dv}{dt}$ | $i(t)=G\,v(t)$ |
| $E_L(t)\triangleq\int_0^{\phi(t)}\hat i(\phi_1)d\phi_1=\frac{\phi^2(t)}{2L}=\frac12Li^2(t)$, for $\phi_M(0)=0,\ L>0$ | $E_C(t)\triangleq\int_0^{q(t)}\hat v(q_1)dq_1=\frac{q^2(t)}{2C}=\frac12Cv^2(t)$, for $q(0)=0,\ C>0$ | $p(t)=v(t)i(t)=\frac{v^2(t)}R=i^2(t)R$, for $R>0$ |

## שקף 3 - תזכורת: מעגלים מסדר I - Transient & Steady State 1st Order ODE
- תופעות מעבר והמצב המתמיד: $\begin{cases}\dot y(t)+\frac1\tau y(t)=x(t),&t>0\\y(0^+)=Y_0\end{cases}\Rightarrow y(t)=y_h(t)+y_p(t)$
- פתרון המד"ר מורכב משני חלקים: פתרון פרטי + פתרון הומוגני. הפתרון הכולל $y(t)$ מקיים את המד"ר + ת"ה.
- Complementary Solution / Natural Response: מציאת הפתרון ההומוגני המקיים את המש' ההומוגנית $x(t)=0$: $\dot y_h+\frac1\tau y_h=0\xrightarrow{LTI}y_h(t)=K_0e^{s_0t}=K_0e^{-t/\tau}$. פונ' עצמית למד"ר מסדר I עם מקדמים קבועים, עם ערך עצמי: $s_0:=-1/\tau$.
- Particular Solution / Forced Response: מציאת הפתרון הפרטי המקיים את המד"ר $x(t)\ne0$: $\dot y_p+\frac1\tau y_p=x(t)$. הפתרון הפרטי $y_p(t)$ נקבע בהתאם לאילוץ!! (תוך התחשבות בפתרון ההומוגני).
- Constant Input & Switch (מסגרת אדומה): $\underbrace{y(t)}_{\text{התגובה הכוללת}}=\underbrace{[y(0^+)-y(\infty)]e^{-t/\tau}}_{\text{תופעות מעבר}}+\underbrace{y(\infty)}_{\text{המצב המתמיד}},\ t\ge0$

## שקף 4 - תזכורת (המשך)
- Transient & Steady State: $\begin{cases}\dot y+\frac1\tau y=x(t),&t>t_0\\y(t_0^+)=Y_0\end{cases}$ → הפתרון הכולל יקיים את המשדי"פ + ת"ה: $y(t)=y_p(t)+y_h(t)$.
- הפתרון ההומוגני יקיים את המש' ההומוגנית: $\frac{dy_h}{dt}+\frac1\tau y_h=0\xrightarrow{LTI}y_h(t)=K_0e^{-(t-t_0)/\tau}$.
- הפתרון הפרטי יקיים את המשדי"פ ויתנהג כמו האילוץ. למשל, עבור אילוץ קבוע $x(t)=A$, נקבל $y_p(t)=K_p=A\tau$ ולכן: $y(t)=K_p+K_0e^{-(t-t_0)/\tau}$. ניתן למצוא את הקבוע $K_0$ מת"ה: $y(t_0^+)=K_p+K_0=Y_0$.
- טבלה (\* בתנאי שלא זהה לפתרון ההומוגני):

| האילוץ $x(t)$ | ניחוש פתרון פרטי $y_p(t)$ |
|---|---|
| $p_n(t),\ n\in\mathbb Z_0^+$ | $P_n(t)$ |
| $\exp(-\alpha t),\ \alpha>0$ (\*) | $A\exp(-\alpha t)$ |
| $t\exp(-\alpha t),\ \alpha>0$ | $(At+B)\exp(-\alpha t)$ |
| $K_1\cos(\omega t+\Phi_1)$ | $A\cos(\omega t)\pm B\sin(\omega t)=K_2\cos(\omega t\mp\Phi_2)$ |

- נקבל שהתגובה הכוללת עבור מעגלי LTI מסדר I עקב ת"ה ועירור כניסה קבוע הינה: $\begin{cases}y(t_0^+)=K_p+K_0\\y(t\to\infty)=K_p\end{cases}$ → (מסגרת אדומה) $y(t)=[y(t_0^+)-y(\infty)]e^{-(t-t_0)/\tau}+y(\infty),\ t\ge t_0$.

## שקף 5 - תרגיל ⟸ שאלה ממבחן
במעגל הנתון, מפסק $S_1$ נפתח ברגע $t_0$ לאחר שהיה סגור עד רגע זה, ואילו מפסק $S_2$ נסגר ברגע $t_0$ לאחר שהיה פתוח עד רגע זה. נסמן את המתח על הקבל $C_1$ ב-$v_1(t)$, את המתח על הקבל $C_2$ ב-$v_2(t)$, ואת זרם הנגד ב-$i_R(t)$, נתון כי $v_2(-\infty)=\lim_{t\to-\infty}v_2(t)=0$.
[מעגל: מקור $V_0$ – מפסק $S_1$ ($t=t_0$) – צומת עם $C_1$ לאדמה – מפסק $S_2$ ($t=t_0$) – נגד $R$ – $C_2$ לאדמה.]
1) מצאו את $i_R(t)$, $v_1(t)$ ו-$v_2(t)$ עבור $-\infty<t<\infty$.
2) מצאו את $v_2(\infty)=\lim_{t\to\infty}v_2(t)$ ואת $v_1(\infty)=\lim_{t\to\infty}v_1(t)$.
3) האם $v_1(\infty)$ ו-$v_2(\infty)$ תלויים ב-$R$? אם כן/לא תנו **גם** נימוק פיזיקלי.
4) מצאו את $v_1(t)$ ו-$v_2(t)$ (עבור $-\infty<t<\infty$) כאשר $R\to0^+$.
5) מצאו את אנרגיית החום $E_R$ המתבזבזת על הנגד בקטע $-\infty<t<\infty$.
6) האם $E_R$ תלויה ב-$R$? אם כן/לא תנו **גם** נימוק פיזיקלי.
7) הראו תוך כדי חישוב שחוק שימור האנרגיה מתקיים במעגל בקטע $t_0\le t<\infty$.

## שקף 6 - תרגיל - מעגל RC מסדר I
1) מצאו את $i_R(t)$, $v_1(t)$ ו-$v_2(t)$ עבור $-\infty<t<\infty$. [ציר זמן: $-\infty$ … $t_0^-$, $t_0$]
- עבור $t<t_0$:
  - KVL @1: $v_1(t_0^-)=V_0\xRightarrow{C\ LTI}i_{C1}(t_0^-)=C_1\frac{dV_0}{dt}=0$
  - OC @2: $i_{C2}(t_0^-)=i_R(t_0^-)=0$
  - נתון: $v_2(-\infty)=\lim_{t\to-\infty}v_2(t)=0$, לכן: $\xRightarrow{C\ LTI}v_2(t_0^-)=v_2(-\infty)+\frac1{C_2}\int_{-\infty}^{t_0^-}i_{c_2}(t)dt=0$

## שקף 7 - תרגיל - RC Circuit
- ברגע המיתוג $t=t_0$, עבור $R>0$:
  - $v_1(t_0^-)=V_0\to v_1(t_0^+)=V_0$ ✓; $v_2(t_0^-)=0\to v_2(t_0^+)=0$ ✓; $v_c(t_0^-)\overset?=v_c(t_0^+)$
  - $\xRightarrow{C\ LTI}v_c(t_0^+)-v_2(t_0^-)=\frac1{C_2}\int_{t_0^-}^{t_0^+}i_c(t)dt=0$ → הזרם דרך הקבלים **חסום**!!! ואינו' לפי רימן → מתחים הקבלים נשארים רציפים.
- (מסגרת אדומה) $i_R(t_0^-)=0\to i_R(t_0^+)=\frac{v_R(t_0^+)}R=\frac{v_1(t_0^+)-v_2(t_0^+)}R=\frac{V_0}R$

## שקף 8 - תרגיל - מעגל RC מסדר I
- עבור $t>t_0$: [מעגל אחרי המיתוג: $C_1$ ($v_1(t_0)=V_0$), $S_2$ סגור, $R$, $C_2$ ($v_2(t_0)=0$); $i_{C1}$ כלפי מטה, $i_R$ ימינה]
- KCL: $-i_{C1}=i_R=i_{C2}$. KVL: $v_1=v_R+v_2\xRightarrow{d/dt}v_1'=v_R'+v_2'$
- $\xRightarrow{R\ LTI}v_1'=Ri_R'+v_2'\xRightarrow{C\ LTI}\frac{i_{C1}}{C_1}=Ri_R'+\frac{i_{C2}}{C_2}\xRightarrow{KCL}\frac{-i_R}{C_1}=Ri_R'+\frac{i_R}{C_2}$
- $\Rightarrow Ri_R'+\left(\frac1{C_1}+\frac1{C_2}\right)i_R=0\Rightarrow$ (מסגרת אדומה) $i_R'(t)+\frac1\tau i_R(t)=0,\ t>t_0$
- $\tau=RC_{eq}=R\left(\frac{C_1C_2}{C_1+C_2}\right)$; $i_R(t_0)=\frac{V_0}R$

## שקף 9 - תרגיל - מעגל RC מסדר I
- $\begin{cases}i_R'+\frac1\tau i_R=0,&t>t_0\\i_R(t_0^+)=\frac{V_0}R\end{cases}\xrightarrow{LTI}i_R(t)=i_h(t)=K_0e^{-(t-t_0)/\tau}$
- ת"ה: $i_R(t_0^+)=\frac{V_0}R\Rightarrow K_0e^0=\frac{V_0}R$
- $i_R(t)=\frac{V_0}Re^{-(t-t_0)/\tau},\ t>t_0\Rightarrow$ (מסגרת אדומה) $i_R(t)=\frac{V_0}Re^{-(t-t_0)/\tau}u(t-t_0),\ \forall t$
- $t<t_0$: $i_R(t)=0$. [גרף ריק של $i_R(t)$]. $\tau=RC_{eq}$; $s_0:=-\frac1\tau=$ [ריק]
- (מסגרת כחולה) ZIR: $K_0=i_R(t_0^+)\Rightarrow i_{ZIR}(t)=i_R(t_0)e^{-(t-t_0)/\tau}$
- $\underbrace{i_R(t)}_{CR}=\underbrace{i_R(t_0^+)e^{-(t-t_0)/\tau}}_{ZIR}+\underbrace{0}_{ZSR}$
- נקבל שהתגובה הכוללת עבור מעגל LTI מסדר I עקב ת"ה, עירור כניסה קבוע ומיתוג הינה: $i_R(t)=[i_R(t_0^+)-0]e^{-(t-t_0)/\tau}+0$ (תופעות מעבר + המצב המתמיד).

## שקף 10 - תרגיל - מעגל RC מסדר I
- $\xRightarrow{C\ LTI}v_c(t)=v_c(t_0)+\frac1C\int_{t_0}^ti_c(t')dt'$; KCL: $-i_{C1}=i_R=i_{C2}$
- $v_1(t)=V_0+\frac1{C_1}\int_{t_0}^t-\left(\frac{V_0}Re^{-(t'-t_0)/\tau}\right)dt'=V_0+\frac{\tau V_0}{C_1R}e^{-(t'-t_0)/\tau}\Big|_{t_0}^t=V_0-\frac{C_2V_0}{C_1+C_2}\left(1-e^{-(t-t_0)/\tau}\right),\ t\ge t_0$
- $v_2(t)=\frac1{C_2}\int_{t_0}^t\left(\frac{V_0}Re^{-(t'-t_0)/\tau}\right)dt'=-\frac{\tau V_0}{C_2R}e^{-(t'-t_0)/\tau}\Big|_{t_0}^t=\frac{C_1V_0}{C_1+C_2}\left(1-e^{-(t-t_0)/\tau}\right),\ t\ge t_0$
- (מסגרת אדומה) $i_R(t)=\frac{V_0}Re^{-(t-t_0)/\tau}u(t-t_0)$; $v_1(t)=V_0-\frac{C_2V_0}{C_1+C_2}\left(1-e^{-(t-t_0)/\tau}\right)u(t-t_0)$; $v_2(t)=\frac{C_1V_0}{C_1+C_2}\left(1-e^{-(t-t_0)/\tau}\right)u(t-t_0)$, $\forall t$. $\tau=RC_{eq}=R\frac{C_1C_2}{C_1+C_2}$.

## שקף 11 - תרגיל - מעגל RC מסדר I
2) מצאו את $v_2(\infty)$ ואת $v_1(\infty)$. 3) האם תלויים ב-$R$? אם כן/לא תנו **גם** נימוק פיזיקלי.
- $\lim_{t\to\infty}v_1(t)=\lim\left(V_0-\frac{C_2V_0}{C_1+C_2}(1-e^{-(t-t_0)/\tau})\right)=V_0-\frac{V_0C_2}{C_1+C_2}=\frac{V_0C_1}{C_1+C_2}$
- $\lim_{t\to\infty}v_2(t)=\frac{V_0C_1}{C_1+C_2}$
- $i_R(t)=\frac{V_0}Re^{-(t-t_0)/\tau}\Rightarrow v_R(\infty)=Ri(\infty)=0\xRightarrow{KVL}$ (מסגרת אדומה) $\forall R>0$: $v_1(\infty)=v_2(\infty)$
- $\underbrace{v_c(t)}_{\text{התגובה הכוללת}}=\underbrace{[v_c(t_0)-v_c(\infty)]e^{-(t-t_0)/\tau}}_{\text{תופעות מעבר}}+\underbrace{v_c(\infty)}_{\text{המצב המתמיד}}$
- $q_1(\infty)=C_1v(\infty)$; $q_2(\infty)=C_2v(\infty)$
- ההתנגדות קובעת את מהירות התהליך, באמצעות קבוע הזמן, אבל לא את חלוקת המטען על פניהם!

## שקף 12 - תרגיל - מעגל RC מסדר I
4) מצאו את $v_1(t)$ ו-$v_2(t)$ כאשר $R\to0^+$.
- $R\to0^+\Rightarrow\tau=RC_{eq}\to0^+\Rightarrow e^{-\frac{t-t_0}\tau}\to0,\ t>t_0$
- • האם בגבול $R\to0^+$ הזרם דרך הנגד יכול להיות קירוב לפונ' המוכללת הלם?
- $\lim_{R\to0^+}v_1(t)=\frac{V_0C_1}{C_1+C_2}$; $\lim_{R\to0^+}v_2(t)=\frac{V_0C_1}{C_1+C_2}$
- (מסגרת אדומה) $v_1(t)\big|_{R\to0^+}=v_2(t)\big|_{R\to0^+}=\frac{V_0C_1}{C_1+C_2},\ t>t_0$
- מחוק שימור מטען: $\sum Q(t_0^-)=\sum Q(t_0^+)\xRightarrow{C\ LTI,\ q=Cv}\sum_{i=1}^2C_iV_{c_i}(t_0^-)=\sum_{i=1}^2C_iV_{c_i}(t_0^+)\Rightarrow\sum C_iV_{c_i}(t_0^-)=V(t_0^+)\sum C_i\Rightarrow V(t_0^+)=\frac{C_1V_0}{C_1+C_2}$

## שקף 13 - תרגיל - מעגל RC מסדר I
5) מצאו את אנרגיית החום $E_R$ המתבזבזת על הנגד בקטע $-\infty<t<\infty$. 6) האם $E_R$ תלויה ב-$R$? נימוק פיזיקלי.
- $i_R(t)=0,\ t<t_0$
- $W^R_{-\infty\to\infty}=\int_{-\infty}^\infty p_R(t)dt=\int v_Ri_R\,dt'=R\int_{-\infty}^\infty i_R^2(t')dt'$
- $W^R=R\int_{t_0}^\infty\left(\frac{V_0}Re^{-(t-t_0)/\tau}\right)^2dt=\frac{V_0^2}R\int_{t_0}^\infty e^{-2(t-t_0)/\tau}dt=\frac{\tau V_0^2}{-2R}e^{-2(t-t_0)/\tau}\Big|_{t_0}^\infty$
- (מסגרת אדומה) $W^R=\frac{\tau V_0^2}{2R}=\frac12C_{eq}V_0^2$
- (מסגרת אדומה) $E_R=\frac12C_{eq}V_0^2\Rightarrow E_R=f(C_{eq},V_0)$
- System: $\sum E=const$; $E_{E_{in}}-W_R=E_{E_{final}}$

## שקף 14 - תרגיל - מעגל RC מסדר I
7) הראו שחוק שימור האנרגיה מתקיים בקטע $t_0\le t<\infty$.
- $E_{initial}-W_R=E_{final}\Rightarrow E_E(t_0)-W^R_{t_0\to\infty}=E_E(\infty)$ :אחרי המיתוג $t_0\le t<\infty$
- $E_{E_1}(t_0)+E_{E_2}(t_0)-W^R_{t_0\to\infty}=E_{E_1}(\infty)+E_{E_2}(\infty)$
- $\frac12C_1V_0^2+0-\frac12\frac{C_1C_2}{C_1+C_2}V_0^2=\frac12C_1\left(\frac{C_1V_0}{C_1+C_2}\right)^2+\frac12C_2\left(\frac{C_1V_0}{C_1+C_2}\right)^2$
- $\frac12C_1V_0^2+0-\frac12\frac{C_1C_2}{C_1+C_2}V_0^2=\frac12(C_1+C_2)\left(\frac{C_1V_0}{C_1+C_2}\right)^2=\frac{C_1^2V_0^2}{2(C_1+C_2)}\Rightarrow C_1^2V_0^2=C_1^2V_0^2$ ✓

## שקף 15 - מעגלים מסדר I - 1st Order Circuits The Complete Response
- $\begin{cases}\dot y+\frac1\tau y=x(t),&t>t_0\\y(t_0^+)=Y_0\end{cases}$. מערכת $LTI$ ≡ מד"ר לינארית עם מקדמים קבועים! התגובה הכוללת $y(t)$ מקיימת את המד"ר + ת"ה. $y(t)$ הפונ' הנעלמת, $x(t)$ האילוץ, ו-$\tau$ קבוע הזמן של המעגל.
- • Transient & Steady State: $y(t)=y_p(t)+y_h(t)$ → (Constant Input & Switch → Unit Step Input $u(\cdot)$) $y(t)=[y(t_0^+)-y(\infty)]e^{-(t-t_0)/\tau}+y(\infty)$ (תופעות מעבר + המצב המתמיד)
- • ZIR & ZSR: $\xrightarrow{Linear\ System}y(t)=y_{ZIR}(t)+y_{ZSR}(t)$ → (Constant Input & Switch → Unit Step Input) $y(t)=\underbrace{y(t_0^+)e^{-(t-t_0)/\tau}}_{ZIR}+\underbrace{y(\infty)\left[1-e^{-(t-t_0)/\tau}\right]}_{ZSR}$
- ➢ במקרים בהם ישנם מס' כניסות שונות למעגל, ניתוח המעגל ופתרון המד"ר יכול להיות מורכב ⟸ לכן, לעיתים נעדיף להשתמש בעקרון הסופרפוזיציה (דורש שימוש **במערכת לינארית**). לכן, במעגלים **לינאריים**, ניתן למצוא את **הפתרון הכולל** ע"י התבוננות בשני מקרים: ZIR - מקרה בו המקורות משותקים, ו-ZSR - מקרה בו ת"ה מאופסים.
- ➢ לעיתים נרצה להיעזר בפתרון מסוים בכדי להסיק באופן ישיר מידע על פתרון אחר ללא ניתוח המד"ר שוב. לשם כך, דרוש כי תגובת המעגל תהיה פונ' לינארית של **עירורי הכניסה** (ZSR), או פונ' לינארית של **ת"ה** (ZIR).

## שקף 16 - מעגלים מסדר I - ZIR & ZSR
- $\xrightarrow{Linear\ System}y(t)=y_{ZSR}(t)+y_{ZIR}(t)$
- התגובה **במצב 0** נקרא פתרון ZSR – Zero State Response (פתרון הומוגני + פתרון פרטי): $\begin{cases}\dot y+\frac1\tau y=x(t)\\y(t_0^+)=0\end{cases}\to y_{ZSR}(t)=y_h(t)+y_p(t)$; $y_p(t)$ תמיד יתנהג כמו האילוץ. $y_{ZSR}(t)\triangleq0,\ t<t_0$.
- עבור מעגל LTI: פתרון ZSR היא פונ' לינארית של עירור הכניסה.
- התגובה עבור **כניסה מאופסת** נקרא פתרון ZIR – Zero Input Response (פתרון הומוגני בלבד): $\begin{cases}\dot y+\frac1\tau y=0\\y(t_0^+)=Y_0\end{cases}\xrightarrow{LTI}y_{ZIR}(t)=Y_0e^{-(t-t_0)/\tau}$
- עבור מעגל LTI: אדיטיביות והומוגניות של פתרון ZIR ⟸ פונ' לינארית של ת"ה:
  - Homogeneity: $ZIR(y(t_0^+)=KY_0)=K\,ZIR(y(t_0^+)=Y_0)$
  - Additivity: $ZIR(y(t_0^+)=Y_{01})+ZIR(y(t_0^+)=Y_{02})=ZIR(y(t_0^+)=Y_{01}+Y_{02})$

## שקף 17 - מעגלים מסדר I - ZIR & ZSR
- ➢ עבור $N$ עירורי כניסה: $\xrightarrow{Linear\ System}y(t)=\sum_{k=1}^Ny_{ZSR_k}(t)+y_{ZIR}(t)$
- לכל $k$: $\begin{cases}\dot y_{ZSR}+\frac1\tau y_{ZSR}=x_k(t)\\y_{ZSR}(t_0^+)=0\end{cases}\to y_{ZSR\,k}(t)=y_{p\,k}(t)+y_{h\,k}(t)$; $y_{ZSR}(t)\triangleq0,\ t<t_0$; $y_{ZSR}(t)=\sum_{k=1}^Ny_{ZSR_k}(t)$
- $\begin{cases}\dot y_{ZIR}+\frac1\tau y_{ZIR}=0\\y_{ZIR}(t_0^+)=Y_0\end{cases}\xrightarrow{LTI}y_{ZIR}(t)=y_h(t)=K_0e^{s_0t}=K_0e^{-t/\tau}$, $s_0:=-\frac1\tau$
- • ZSR זו **מערכת לינארית** ⟸ כפוף של עירור הכניסה. • ZIR זו מערכת **לא** לינארית - פונ' לינארית של **ת"ה**.

## שקף 18 - תרגיל - מעגל RC פתרון ZIR & ZSR
עבור המעגל הבא, $v_s(t)$ ו-$i_s(t)$ הינם מקורות ב"ת: $v_s(t)=\sin(t)u(t)$, $i_s(t)=3e^{-2t}u(t)$. ונתונים ערכי הרכיבים: $C=1$ (F), $v_c(0)=3$ V, $R_1=R_2=\frac12$ ($\Omega$).
[מעגל: $v_s$ – $R_1$ – $C$ ($+v_c-$) – צומת; $R_2$ מהצומת לאדמה; $i_s$ (חץ כלפי מעלה) במקביל ל-$R_2$.]
• מצאו את התגובה הכוללת של מתח הקבל $v_c(t)$ עבור $t\ge0$.

## שקף 19 - תרגיל - מעגל RC פתרון ZIR & ZSR
[המרת מקורות: $i_s\|R_2$ → מקור מתח $v_{th}(t)=R_2i_s(t)$ בטור עם $R_2$; ואז מעגל אחד: $v_{in}(t)$ – $C$ – $R_{eq}$]
- $v_{in}(t)=v_s(t)-R_2i_s(t)=\sin(t)u(t)-\frac123e^{-2t}u(t)$; $R_{eq}=R_1+R_2=\frac12+\frac12=1$ ($\Omega$); $v_c(0)=3$ V; $C=1$ (F).

## שקף 20 - תרגיל - מעגל RC פתרון ZIR & ZSR
- KCL: $i=i_c=i_R$. KVL: $-v_{in}+v_c+v_R=0\Rightarrow v_c+v_R=v_{in}$
- $\xRightarrow{R\ LTI}v_c+R_{eq}i_R=v_{in}\xRightarrow{KCL}v_c+R_{eq}i_c=v_{in}\xRightarrow{C\ LTI}v_c+R_{eq}C\dot v_c=v_{in}\Rightarrow\dot v_c+\frac1{R_{eq}C}v_c=\frac{v_{in}}{R_{eq}C}$
- $v_c(0^-)=3$ (V); $v_{in}=v_s-R_2i_s$; $R_{eq}=R_1+R_2$
- (מסגרת אדומה) $\dot v_c(t)+\frac1\tau v_c(t)=\frac{v_{in}}\tau$; $\tau=R_{eq}C=(R_1+R_2)C=1$ (sec); $C=1$ (F), $R_1=R_2=\frac12$ ($\Omega$)
- תזכורת: [מקור $V_0$ עם מפסק ב-$t=t_0$ ≡ מקור $v_s(t)=V_0u(t-t_0)$]; $u(t)=\begin{cases}0,&t<t_0\\1,&t>t_0\end{cases}$ [גרף מדרגה ב-$t_0$; כך כתוב, $u(t)$ עם $t_0$]

## שקף 21 - תרגיל - מעגל RC פתרון ZIR & ZSR
- $\begin{cases}\dot v_c+v_c=\sin(t)u(t)-\frac32e^{-2t}u(t)\\v_c(0)=3\ (V)\end{cases}$, $\tau=R_{eq}C=1$ (sec) $\xrightarrow{Linear\ System}v_c(t)=v_{ZIR}(t)+\sum_{k=1}^2v_{ZSR_k}(t)$
- שלושה תתי-מעגלים:
  - $ZIR[v_c(t)]$: $\dot v_c+v_c=0$, $v_c(0)=3$ → $v_{in}(t)=0$, $v_c(0)=3$ (V). [מעגל $C$–$R_{eq}$]
  - $ZSR_{v_s}[v_c(t)]$: $\dot v_c+v_c=\sin(t)$, $v_c(0)=0$ → $v_c(0)=0$, $v_s(t)=\sin(t)u(t)$. [מעגל עם $v_s$, $R_1$, $C$, $R_2$]
  - $ZSR_{i_s}[v_c(t)]$: $\dot v_c+v_c=-\frac32e^{-2t}$, $v_c(0)=0$ → $v_c(0)=0$, $i_s(t)=3e^{-2t}u(t)$. [מעגל עם $R_1$, $C$, $R_2$, $i_s$]

## שקף 22 - תרגיל - ZIR of RC Circuit
- • עבור **ZIR**: תרומת ת"ה לתגובה הכוללת $v_c$ ⟸ **מאפסים את המקורות הב"ת**. $v_s(t)=0$, $i_s(t)=0$; $v_{in}(t)=0$; $v_c(0)=3$ (V); $C=1$ (F).
- $\begin{cases}\dot v_c+v_c=0,&t\ge0\\v_c(0)=3\ (V)\end{cases}\xrightarrow{LTI}v_{ZIR}(t)=v_h(t)=K_0e^{s_0t}=K_0e^{-t/\tau}$
- $v_{ZIR}$ פריקת הקבל על הנגדים. $v_c(0)=3\Rightarrow K_0e^0=3\Rightarrow$ (מסגרת אדומה) $v_{ZIR}(t)=3e^{-t},\ t\ge0$
- (מסגרת כחולה) $K_0=v_c(0)\Rightarrow ZIR=v_c(0)e^{-t/\tau}$
- [גרף ריק $v_{ZIR}(t)$]. $\tau=R_{eq}C=(R_1+R_2)C=1$ (sec); $s_0:=-\frac1\tau=$ [ריק]; $R_{eq}=1$ ($\Omega$).

## שקף 23 - תרגיל - Sinusoidal Input - ZSR of RC Circuit
- • עבור **ZSR**: תרומת **המקורות** לתגובה הכוללת $v_c$ ⟸ **מאפסים את ת"ה**.
- $\begin{cases}\dot v_c+v_c=\sin(t),&t\ge0\\v_c(0)=0\end{cases}$; $ZSR_{v_s}[v_c(t)]=v_{h1}(t)+v_{p1}(t),\ t\ge0$
- $\xRightarrow{LTI}v_{h1}(t)=K_1e^{-t/\tau}$; $v_{p1}(t)$ תמיד יתנהג כמו האילוץ: $v_{p1}(t)=K_2\sin(\omega t)+K_3\cos(\omega t)$, $\omega=1$ (rad/sec)
- $\dot v_{p1}+\frac1\tau v_{p1}=\sin(t)$: $[K_2\cos(t)-K_3\sin(t)]+K_2\sin(t)+K_3\cos(t)=\sin(t)$ → $\begin{cases}K_2-K_3=1\\K_2+K_3=0\end{cases}\Rightarrow2K_2=1\Rightarrow K_2=\frac12,\ K_3=-\frac12$
- $ZSR_{v_s}[v_c(t)]=K_1e^{-t}+\frac12\sin(t)-\frac12\cos(t),\ t\ge0$
- ת"ה אפס: $v_{ZSR_{v_s}}(0)=0\Rightarrow K_1e^0+0-\frac12=0\Rightarrow K_1=\frac12$
- (מסגרת אדומה) $v_{ZSR_{v_s}}(t)=\left[\frac12e^{-t}+\frac1{\sqrt2}\cos\left(t-\frac{3\pi}4\right)\right]u(t),\ \forall t$
- $R\cos(t-\phi)=R\cos(\phi)\cos(t)+R\sin(\phi)\sin(t)$; $a=R\cos(\phi)$, $b=R\sin(\phi)$ ⟺ $R=\sqrt{a^2+b^2}$, $\phi=\tan^{-1}\frac ba$; $a<0\Rightarrow\phi+\pi$.
- $\tau=R_{eq}C=(R_1+R_2)C=1$ (sec)

## שקף 24 - תרגיל - Exponential Input - ZSR of RC Circuit
- • עבור **ZSR**: תרומת **המקורות** לתגובה הכוללת $v_c$ ⟸ **מאפסים את ת"ה**.
- $\begin{cases}\dot v_c+v_c=-\frac32e^{-2t},&t\ge0\\v_c(0)=0\end{cases}$; $ZSR_{i_s}[v_c(t)]=v_{h2}(t)+v_{p2}(t),\ t\ge0$
- $\xRightarrow{LTI}v_{h2}(t)=K_4e^{-t/\tau}$; $v_p(t)$ תמיד יתנהג כמו האילוץ ⟸ $\alpha=2$ (s$^{-1}$): $v_{p2}(t)=K_5e^{-2t}$
- $\dot v_{p2}+v_{p2}=-\frac32e^{-2t}$: $(-2K_5e^{-2t})+K_5e^{-2t}=-\frac32e^{-2t}\Rightarrow K_5=\frac32$
- $ZSR_{i_s}[v_c(t)]=K_4e^{-t}+\frac32e^{-2t},\ t\ge0$; ת"ה אפס: $v_{ZSR_{i_s}}(0)=0\Rightarrow K_4e^0+\frac32e^0=0\Rightarrow K_4=-\frac32$
- (מסגרת אדומה) $v_{ZSR_{i_s}}(t)=\frac32\left(e^{-2t}-e^{-t}\right)u(t),\ \forall t$
- [מעגל עם $i_s$ בלבד, $v_c(0^-)=0$]; $\tau=R_{eq}C=(R_1+R_2)C=1$ (sec)

## שקף 25 - תרגיל - ZIR & ZSR of RC Circuit
- $\begin{cases}\dot v_c+v_c=\sin(t)u(t)-\frac32e^{-2t}u(t),&t\ge0\\v_c(0)=3\ (V)\end{cases}\xrightarrow{Linear\ System}v_c(t)=v_{ZIR}(t)+\sum_{k=1}^Nv_{ZSR_k}(t),\ t\ge0$
- (מסגרת אדומה) $\underbrace{v_c(t)}_{\text{Complete Response}}=\underbrace{3e^{-t}}_{\text{Zero-Input Response}}+\underbrace{\left[\frac12e^{-t}+\frac1{\sqrt2}\cos\left(t-\frac{3\pi}4\right)\right]+\left[\frac32\left(e^{-2t}-e^{-t}\right)\right]}_{\text{Zero-State Responses}},\ t\ge0$
- $\tau=R_{eq}C=(R_1+R_2)C=1$ (sec); $s_0:=-\frac1\tau$

## שקף 26 - מבוא - תורת המערכות
- מעגל חשמלי המכיל רכיבי LTI ⟸ מד"ר לינארית עם מקדמים קבועים ⟸ מערכת לינארית וקבועה בזמן (LTI).
- • **מערכת**: מע' כניסה-יציאה Input/Output היא העתקה $F:X\to Y$, כאשר $X$ ו-$Y$ קבוצות (פונ' על $\mathbb R$ או $\mathbb R^2$...) הכניסות והיציאות, בהתאמה.
- [דיאגרמה: $x\in X\to[F]\to y=F(x)\in Y$]
- כלומר לכל $x\in X$ קיים $y\in Y$ **יחיד** כך שמתקיים $y=F(x)$.

## שקף 27 - מבוא - תורת המערכות, Linearity
- • מערכת לינארית (Linear System): מערכת כניסה-יציאה $F:X\to Y$ כאשר $X$ ו-$Y$ מרחבים וקטוריים (מעל $\mathbb R$ או $\mathbb C$) ו-$F$ הינה העתקה לינארית. $X$ ו-$Y$ יקראו מרחבי הכניסות והיציאות, בהתאמה. נאמר כי המע' היא לינארית אם מתקיים: $F(\alpha_1x_1+\alpha_2x_2)=\alpha_1F(x_1)+\alpha_2F(x_2)$
- [דיאגרמה: $x_1,x_2\in X$; $x_1+x_2\in X$; $\alpha_1x_1+\alpha_2x_2\in X$ → Linear $F$ → $y_1=F(x_1)$, $y_2=F(x_2)\in Y$; $F(x_1+x_2)=F(x_1)+F(x_2)$; $F(\alpha_1x_1+\alpha_2x_2)=\alpha_1F(x_1)+\alpha_2F(x_2)=\alpha_1y_1+\alpha_2y_2$]
- [דיאגרמת בלוקים: הכפלה ב-$\alpha_1,\alpha_2$ וסכימה לפני $F$ ⟺ $F$ על כל כניסה ואז הכפלה וסכימה]
- ➢ עקרון הסופרפוזיציה (Superposition Principle): עבור מע' לינארית, סה"כ התגובה הנגרמת ע"י מספר עירורי כניסה ב"ת, הינה סכום התגובות שהיו נגרמות ע"י כל עירור כניסה בנפרד.
- $\alpha_1x_1(t)+\alpha_2x_2(t)+\dots+\alpha_Nx_N(t)\to[\text{Linear }ZSR\{\cdot\}]\to y(t)=\alpha_1F(x_1)+\alpha_2F(x_2)+\dots+\alpha_NF(x_N)$

## שקף 28 - מבוא - תורת המערכות, Time-Invariance
- • אופרטור הזזה (The Shift Operator): עבור $f:\mathbb R\to\mathbb R$ ועבור $\tau\in\mathbb R$, נגדיר $(S_\tau f):\mathbb R\to\mathbb R$. $f(t)$ היא פונ' של הזמן, $S_\tau$ הינו אופרטור ההזזה. $(S_\tau f)(t)=(S_\tau f)_t=f(t-\tau)$; $S_\tau f=f_\tau$. [דיאגרמה: $f(t)\to[S_\tau]\to f(t-\tau)$]
- • תכונת הקביעות בזמן (Time-Invariance Property): אם $F:x(t)\to y(t)$, אזי $F:x(t-\tau)\to y(t-\tau)$. [דיאגרמה: $x(t),x(t-\tau)\in X\to[F]\to y(t)=F(x(t)),\ y(t-\tau)=F(x(t-\tau))\in Y$]
- • סיבתיות (Causality): • תגובת מערכת סיבתית בזמן נתון תלויה בערכי הכניסה עד אותו רגע בלבד, ולא בערכים עתידיים. תנאי הכרחי ומספיק לסיבתיות הוא: $h(t,\tau)=0,\ \forall t<\tau$.

## שקף 29 - מבוא - תורת המערכות, LTI Systems
- • מעגל חשמלי המכיל רכיבי LTI - הינו מע' LTI עבור תגובה למצב אפס (ZSR).
- • ZIR (תגובה לכניסה אפס) - מצב התחלתי של המערכת (לא מושפע מאותות הכניסה). ZIR אינה מע'.
- ➢ עבור מערכת (ZSR) מע' לינארית וקבועה בזמן (LTI) מתקיימת תכונת החילופיות עם אופרטורים לינאריים כגון אינטגרציה, נגזרת, כפל בסקלר, הזזה בזמן:
- [דיאגרמה: $x(t)\to[D\{\cdot\}]\to D\{x(t)\}\to[\text{LTI }F\{\cdot\}]\to F(Dx)$ ≡ $x(t)\to[\text{LTI }F\{\cdot\}]\to F\{x(t)\}\to[D\{\cdot\}]\to D(Fx)$]
- כלומר, אם תגובת המע' עבור אות כניסה מסוים ידועה, ⟸ ניתן למצוא את אות המוצא עבור כל אות כניסה חדש שהינו פונ' המוחזרת מהפעלת אופרטור לינארי כלשהו על אות הכניסה הנתון, ע"י הפעלת אותו אופרטור לינארי על אות המוצא הנתון.

## שקף 30 - תרגיל - ZIR & ZSR of RC Circuit
עבור המעגל הבא, ערכי הרכיבים הינם: $R_1=1$ ($\Omega$), $R_2=3$ ($\Omega$), $C=2$ (F). נתון כי: $v_c(0^-)=2$ (V).
[מעגל: $v_s$ – $R_1$ – צומת; $C$ מהצומת לאדמה; $R_2$ במקביל ל-$C$.]
[גרף $v_s(t)$: 1 בקטע $0<t<2$; 3 בקטע $2<t<3$; 4 בקטע $3<t<4$; ירידה ל-0 ב-$t=4$ (קו מקווקו); הלם (חץ אדום) ב-$t=5$.]
1) עבור אות הכניסה $v_s(t)=u(t)$, מצאו את התגובה הכוללת של מתח הקבל $v_c(t)$ לכל $t\ge0$?
2) עבור אות הכניסה $v_s(t)=\delta(t)$, מצאו את התגובה הכוללת של מתח הקבל $v_c(t)$ לכל $t>0$?
3) כעת, נתון אות הכניסה הבא, מצאו את התגובה הכוללת של מתח הקבל $v_c(t)$ לכל $t>0$?

## שקף 31 - תזכורת - מעגל RC
- KVL @1: $v_c=v_{R_2}$. KVL @2: $-v_s+v_{R_1}+v_c=0\Rightarrow v_{R_1}=v_s-v_c$. KCL @a: $-i_{R_1}+i_c+i_{R_2}=0\Rightarrow i_{R_1}=i_c+i_{R_2}$
- $\xRightarrow{R\ LTI}\frac{v_{R_1}}{R_1}=i_c+\frac{v_{R_2}}{R_2}\xRightarrow{C\ LTI}\frac{v_{R_1}}{R_1}=C\dot v_c+\frac{v_{R_2}}{R_2}$
- $\xRightarrow{KVL@1}\frac{v_{R_1}}{R_1}=C\dot v_c+\frac{v_c}{R_2}\xRightarrow{KVL@2}\frac{v_s-v_c}{R_1}=C\dot v_c+\frac{v_c}{R_2}$
- $\Rightarrow C\dot v_c+\left(\frac1{R_1}+\frac1{R_2}\right)v_c=\frac{v_s}{R_1}\Rightarrow$ (מסגרת אדומה) $\dot v_c(t)+\frac1\tau v_c(t)=\frac{v_s}{CR_1},\ t>0$
- $\tau=G_{eq}^{-1}C=R_{eq}C=(R_1\|R_2)C=\left(\frac{R_1R_2}{R_1+R_2}\right)C$; $s_0:=-\frac1\tau=-\frac1{R_{eq}C}=-G_{eq}C^{-1}$
- $v_c(0^-)\overset?=v_c(0^+)$ → (מסגרת אדומה) $v_c(0^-)=2=v_c(0^+)$

## שקף 32 - תרגיל - ZIR & ZSR of RC Circuit
1. עבור אות הכניסה $v_s(t)=u(t)$, מצאו את $v_c(t)$ לכל $t\ge0$?
- $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{u(t)}{CR_1}\\v_c(0^-)=2\ (V)\end{cases}$, $\tau=R_{eq}C=(R_1\|R_2)C=\frac32$ (sec). $u(t)\to[\text{Linear System}]\to v_c(t)=v_{ZIR}(t)+v_{ZSR}(t)$
- ZIR: $\begin{cases}\dot v_c+\frac1\tau v_c=0,&t\ge0\\v_c(0)=2\ (V)\end{cases}$; $v_c(0^-)=2=v_c(0^+)\xrightarrow{LTI}v_{ZIR}(t)=v_c(0)e^{-t/\tau}=2e^{-\frac23t},\ t\ge0$. $v_c(0^+)=2$ (V). $v_{ZIR}$ פריקת הקבל על הנגדים.
- ZSR: $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{u(t)}{CR_1}\\v_c(0)=0\end{cases}\to\begin{cases}\dot v_c+\frac1\tau v_c=\frac1{CR_1},&t\ge0\\v_c(0)=0\end{cases}$; $v_c(0^-)=0=v_c(0^+)$; $s(t)=ZSR_0(u(t)):=0,\ t<0$; $s(t)=0.75\left(1-e^{-\frac23t}\right)u(t),\ \forall t$. $v_{ZSR}$ טעינת הקבל ע"י המקור.
- ➢ התגובה הכוללת עבור מעגלי LTI מסדר I עקב ת"ה ועירור כניסה קבוע + מיתוג הינה: $\underbrace{v_c(t)}_{\text{התגובה הכוללת}}=\underbrace{v_c(\infty)}_{\text{המצב המתמיד}}+\underbrace{[v_c(t_0^+)-v_c(\infty)]e^{-(t-t_0)/\tau}}_{\text{תופעות מעבר}}$

## שקף 33 - תרגיל - ZIR & ZSR of RC Circuit
1. (המשך) $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{u(t)}{CR_1}\\v_c(0^-)=2\ (V)\end{cases}$, $\tau=\frac32$ (sec) $\xrightarrow{Linear\ System}v_c(t)=v_{ZIR}(t)+v^u_{ZSR}(t),\ t\ge0$
- [מעגל: $u(t)$, $R_1=1$ ($\Omega$), $C=2$ (F), $v_c(0^-)=2$ (V), $R_2=3$ ($\Omega$)]; $v_c(0^-)=2=v_c(0^+)$
- (מסגרת אדומה) $v_{c,step}=s(t)=ZSR_0[u(t)]$; $\underbrace{v_c(t)}_{\text{Complete Response}}=\underbrace{2e^{-2t/3}}_{\text{Zero-Input Response}}+\underbrace{0.75\left(1-e^{-2t/3}\right)}_{\text{Zero-State Response}},\ t\ge0$
- $v_c(t)=\left[2e^{-\frac23t}+0.75\left(1-e^{-\frac23t}\right)\right]u(t)$
- $\underbrace{v_c(t)}_{\text{Complete Response}}=\underbrace{0.75}_{\text{Steady state}}+\underbrace{[2-0.75]e^{-2t/3}}_{\text{Transient}}$
- [גרף ריק $v_c(t)$]

## שקף 34 - תזכורת - ZIR of RC Circuit
- • **ZIR**: תרומת ת"ה לתגובה הכוללת של המעגל ⟸ במקרה זה, **מאפסים את** המקורות הב"ת. $v_s(t)=0$.
- $\begin{cases}\dot v_c+\frac1\tau v_c=0,&t\ge0\\v_c(0)=2\ (V)\end{cases}\xrightarrow{LTI}v_{ZIR}(t)=v_c(0)e^{-t/\tau}$ → (מסגרת אדומה) $v_{ZIR}(t)=2e^{-\frac23t},\ t\ge0$. $v_{ZIR}$ פריקת הקבל על הנגדים.
- [מעגל: $R_1=1$ ($\Omega$), $C=2$ (F), $v_c(0^+)=2$ (V), $R_2=3$ ($\Omega$)]; $\tau=R_{eq}C=(R_1\|R_2)C=\left(\frac{R_1R_2}{R_1+R_2}\right)C=\frac32$ (sec); $s_0:=-\frac1\tau$

## שקף 35 - תזכורת - Step Response - ZSR of RC Circuit
- • עבור **ZSR**: תרומת **המקורות** לתגובה הכוללת ⟸ במקרה זה, **מאפסים** את ת"ה. $v_c(0^-)=0$.
- $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{u(t)}{CR_1}\\v_c(0)=0\end{cases}$, $\tau=\frac32$ (sec); $v_{ZSR}(t)=v_h(t)+v_p(t),\ t\ge0$
- $\dot v_h+\frac1\tau v_h=0\Rightarrow v_h(t)=K_1e^{-t/\tau}$; $\dot v_p+\frac1\tau v_p=\frac12,\ t\ge0$; $v_p(t)=K_2$ const ($v_p$ תמיד יתנהג כמו האילוץ). $0+\frac23K_2=\frac12\Rightarrow K_2=\frac34$
- $v_{ZSR}(t)=K_1e^{-\frac23t}+\frac34,\ t\ge0$; ת"ה אפס $v_{ZSR}(0)=0\Rightarrow K_1e^0+\frac34=0\Rightarrow K_1=-\frac34$
- (מסגרת אדומה) $s(t)=\left(0.75-0.75e^{-\frac23t}\right)u(t),\ \forall t$. $v_{ZSR}$ טעינת הקבל ע"י המקור.
- $s(t)=ZSR_0(u(t))$ תגובת הקבל למדרגה. $s(t)=ZSR_0(u(t))\Rightarrow s(t)=v_c(\infty)+[0-v_c(\infty)]e^{-t/\tau}$
- ➢ התגובה הכוללת עבור מעגלי LTI מסדר I עקב ת"ה ועירור כניסה קבוע הינה: $v_c(t)=v_c(\infty)+[v_c(t_0^+)-v_c(\infty)]e^{-(t-t_0)/\tau}$

## שקף 36 - תרגיל - ZIR & ZSR of RC Circuit
2) עבור אות הכניסה $v_s(t)=\delta(t)$, מצאו את $v_c(t)$ לכל $t>0$?
- $D\{F\{x(t)\}\}=F\{D\{x(t)\}\}$. דרך א': שימוש בתכונה של מע' LTI: $v_c^u(t)=v_{ZIR}(t)+s(t)$; $v_c^\delta(t)=v_{ZIR}(t)+h(t)=v_{ZIR}(t)+\dot s(t),\ t>0$
- $ZSR_0\left[\frac d{dt}[u(t)]\right]=\frac d{dt}\left[ZSR_0[u(t)]\right]$; $\dot u(t)=\delta(t)$; $\dot s(t)=h(t)$
- ➢ תגובת ZIR נשארת ללא שינוי (אין תלות במקורות, רק התרומה של ת"ה). $v_{ZIR}(t)=2e^{-\frac23t},\ t\ge0$
- ➢ **רק** תגובת ZSR מושפעת משינוי המקור (כאשר ת"ה מאופסים).
- $v^{u(t)}_{ZSR}(t)=s(t)=0.75\left(1-e^{-\frac23t}\right)u(t),\ \forall t$
- $v^{\delta(t)}_{ZSR}(t)=h(t)=\dot s(t)=\frac d{dt}\left[0.75\left(1-e^{-\frac23t}\right)u(t)\right]=0.75\left(1-e^{-\frac23t}\right)\delta(t)+\left(\frac34\cdot\frac23e^{-\frac23t}\right)u(t)=\frac12e^{-\frac23t}u(t)$
- $v^{\delta(t)}_{ZSR}(t)=h(t)=\frac12e^{-\frac23t}u(t),\ \forall t$
- היות ותגובת מע' LTI עבור מדרגה ידועה ⟸ ניתן למצוא את התגובה להלם, ע"י הפעלת אופרטור הגזירה על התגובה למדרגה.
- (מסגרת אדומה) $v_c^\delta(t)=2e^{-\frac23t}+\frac12e^{-\frac23t},\ t>0\Rightarrow v_c^\delta(t)=\left(2e^{-\frac23t}+\frac12e^{-\frac23t}\right)u(t)$; $v_c(0^-)\overset?=v_c(0^+)$

## שקף 37 - תרגיל - ZIR & ZSR of RC Circuit
2) (המשך) $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{\delta(t)}{CR_1}\\v_c(0^-)=2\ (V)\end{cases}$, $\tau=\frac32$ (sec). דרך ב': לפתור מחדש + איזון הלמים. $h(t)=ZSR_0[\delta(t)]$; $v_c(t)=v_{ZIR}(t)+v^\delta_{ZSR}(t),\ t\ge0$
- (מסגרת אדומה) $\underbrace{v_c(t)}_{\text{Complete Response}}=\underbrace{2e^{-\frac23t}}_{\text{Zero-Input Response}}+\underbrace{\frac12e^{-\frac23t}}_{\text{Zero-State Response}},\ t>0$
- [מעגל: $\delta(t)$, $R_1=1$, $C=2$, $v_c(0^-)=2$, $R_2=3$; גרף ריק $v_c(t)$]
- $\dot v_c\propto\delta(t)\to$ לא רציף; $v_c\propto u(t)\to$ **לא רציף** $\to v_c(0^-)\ne v_c(0^+)$
- ניתן למצוא את הערך של ת"ה $v_c(0^+)$ מתוך **איזון הלמים**.
- ➢ תגובת ZIR נשארת ללא שינוי. $v_{ZIR}(t)=2e^{-\frac23t},\ t\ge0$. ➢ **רק** תגובת ZSR (ת"ה אפס) מושפעת משינוי המקור.

## שקף 38 - תרגיל - ZIR & ZSR of RC Circuit
3) כעת, נתון אות הכניסה הבא, מצאו את $v_c(t)$ לכל $t>0$? [אותו גרף $v_s(t)$ ואותו מעגל: $R_1=1$, $C=2$, $v_c(0^-)=2$, $R_2=3$]
- $v_s(t)=u(t)-u(t-2)+3u(t-2)-3u(t-3)+4u(t-3)-4u(t-4)+2\delta(t-5)$
- $v_s(t)=u(t)+2u(t-2)+u(t-3)-4u(t-4)+2\delta(t-5)$
- • מכיוון שמצאנו בסעיפים הקודמים את התגובה למדרגה ואת התגובה להלם של מע' LTI הנתונה, נרצה לבטא את אות הכניסה כקומבינציה לינארית של פונ' מדרגה ופונ' הלם מוזזות ⟸ ונשתמש בעקרון הסופרפוזיציה.
- $v_s(t)=\sum_{k=1}^{N=5}v_{s,k}(t)\to[\text{LTI System}]\to v_c(t)=v_{ZIR}(t)+\sum_{k=1}^{N=5}v_{ZSR,k}(t)$

## שקף 39 - תרגיל - ZIR & ZSR of RC Circuit
3) (המשך) ➢ תגובת ZIR נשארת ללא שינוי (אין תלות במקורות, רק בת"ה): $v_{ZIR}(t)=2e^{-\frac23t},\ t\ge0$.
- ➢ **רק** תגובת ZSR (ת"ה אפס) מושפעת משינוי המקור. לכן עבור מע' LTI, אות המוצא יהיה סופרפוזיציה של הכניסות:
- [דיאגרמה: $u(t)\to[ZSR]\to s(t)=0.75(1-e^{-2t/3})u(t)$; $\delta(t)\to h(t)=\dot s(t)=0.5e^{-2t/3}u(t)$; $x_{in}(t)=\sum_{k=1}^{N=5}x_k(t)\to v_{ZSR}(t)=\sum v_{ZSR,k}(t)$; חצים $\frac d{dt}$ בין $u$ ל-$\delta$ ובין $s$ ל-$h$, ו-$\int_{-\infty}^t$ בכיוון ההפוך]
- נשתמש בתכונות הלינאריות + קביעות בזמן: $v_s(t)=u(t)+2u(t-2)+u(t-3)-4u(t-4)+2\delta(t-5)\to v_c(t)=s(t)+2s(t-2)+s(t-3)-4s(t-4)+2h(t-5)$
- $v_s(t)=\sum v_{s,k}(t)\to[\text{LTI System}]\to v_c(t)=v_{ZIR}(t)+\sum v_{ZSR,k}(t),\ t>0$
- $v_c(t)=2e^{-\frac23t}u(t)+0.75\left(1-e^{-2t/3}\right)u(t)+1.5\left(1-e^{-2(t-2)/3}\right)u(t-2)+0.75\left(1-e^{-2(t-3)/3}\right)u(t-3)-3\left(1-e^{-2(t-4)/3}\right)u(t-4)+e^{-2(t-5)/3}u(t-5)$

## שקף 40 - תרגיל ⟸ שאלה ממבחן
במעגל הבא, הדיודה אידיאלית וערכי הרכיבים הינם: $R=1\,\Omega$, $C=1$ F. נסמן את מתח הקבל ב-$v(t)$. נתון כי: $v_c(0)=\frac12$ (V).
[מעגל: $i_s$ (חץ כלפי מעלה) – צומת עליון; $R$ מהצומת לאדמה; דיודה $D$ (אנודה בצד $R$) מהצומת אל $C$; $C$ לאדמה, $+$ למעלה.]
1) לכל $-\infty<t<\infty$, מצאו את תגובת מתח הקבל לאות $i_s(t)=u(t)$? נסמן תגובה זו ב-$v_{step}(t)$.
2) לכל $-\infty<t<\infty$, מצאו את תגובת מתח הקבל לאות $i_s(t)=t\,u(t)$? נסמן תגובה זו ב-$v_{ramp}(t)$.
3) האם מתקיים $\frac d{dt}v_{ramp}(t)=v_{step}(t)$? נמקו.
4) חזרו על סעיפים 1 ו-2 כאשר עתה ידוע $v_c(0)=0$.
5) האם עכשיו, תחת ההנחה $v_c(0)=0$, מתקיים השוויון בסעיף 3? נמקו.

## שקף 41 - תרגיל - NLTI Circuit
1) לכל $-\infty<t<\infty$, מצאו את תגובת מתח הקבל לאות $i_s(t)=u(t)$? נסמן ב-$v_{step}(t)$. נתון: $C=1$ (F), $R=1$ ($\Omega$).
- [מעגל: $i_s(t)=u(t)$, $R$, $D$, $C$, $v_c(0)=\frac12$ (V); צמתים מסומנים $v_R$, $v_c$]
- עבור $-\infty<t<0$: $i_s(t)=u(t):=0,\ t<0$ [מעגל עם הדיודה כנתק]
- $\xRightarrow{D\ open,\ i_D=0}i_s=i_R\Rightarrow i_R=0\Rightarrow v_R=0$. KVL: $-v_R+v_D+v_c=0\Rightarrow v_D=v_R-v_c$
- $v_D=-v_c(0)=-\frac12$ (V) $<0$; $v_D<0$ :D אכן בנתק.
- (מסגרת אדומה) $v_c(0)=v_c(-\infty)=\frac12$ (V); $v_c(t)=\frac12u(-t)$
- ברגע $t=0$ → עבור $0<t<\infty$: $i_s(t)=u(t):=1,\ t>0$ [מעגל עם הדיודה כקצר]
- תזכורת: עבור דיודה אידיאלית: [אופיין: קצר $v_D=0$ (קו אנכי), נתק $i_D=0$ (קו אופקי)]

## שקף 42 - תרגיל - NLTI Circuit
1) (המשך) עבור $t\ge0$: D בקצר (רכיב LTI) ניתן להתייחס לפתרון של מע' LTI רגילה בתחום הזמן.
- KVL: $v_R=v_c$. KCL @a: $i_s=i_R+i_c\xRightarrow{R\ LTI}i_s=\frac{v_R}R+i_c\xRightarrow{C\ LTI}i_s=\frac{v_R}R+C\dot v_c\xRightarrow{KVL}i_s=\frac{v_c}R+C\dot v_c$
- $\Rightarrow C\dot v_c+\frac1Rv_c=i_s\Rightarrow$ (מסגרת אדומה) $\dot v_c(t)+\frac1\tau v_c(t)=\frac{u(t)}C$
- $\tau=RC=1$ (sec); $s_0:=-\frac1\tau=$ [ריק]; $v_c(0^-)\overset?=v_c(0^+)$
- [מעגל: $i_s$, $R$, $C$ במקביל, צומת $a$]; $u(t):=1,\ t>0$; $C=1$ (F), $R=1$ ($\Omega$)

## שקף 43 - תרגיל - NLTI Circuit
1) (המשך) עבור $t\ge0$: D בקצר (רכיב LTI) ניתן להתייחס לפתרון של מע' LTI רגילה בתחום הזמן.
- נרצה רק את תרומת המקור לתגובת מתח הקבל: $s(t)=ZSR_0[u(t)]$
- $\begin{cases}\dot v_c+v_c=1,&t\ge0\\v_c(0)=0\end{cases}$; $v_c(t)=v_h(t)+v_p(t),\ t\ge0$
- $\dot v_h+v_h=0\Rightarrow v_h(t)=K_0e^{-t/\tau}$; $\dot v_p+v_p=1$, $v_p(t)=K_1$ const ($v_p$ תמיד יתנהג כמו האילוץ); $0+K_1=1\Rightarrow K_1=1$
- $v_c(t)=K_0e^{-t}+1,\ t\ge0$; $v_c(0)=0\Rightarrow K_0e^0+1=0\Rightarrow K_0=-1\Rightarrow$
- (מסגרת כחולה) $v_{step}(t)=\begin{cases}0,&t<0\\1-e^{-t},&t\ge0\end{cases}=(1-e^{-t})u(t)$

## שקף 44 - תרגיל - NLTI Circuit
2) לכל $-\infty<t<\infty$, מצאו את תגובת מתח הקבל לאות $i_s(t)=t\,u(t)$? נסמן ב-$v_{ramp}(t)$. נתון: $C=1$ (F), $R=1$ ($\Omega$); $v_c(0)=\frac12$ (V).
- [מעגל: $i_s(t)=r(t)$, $R$, $D$, $C$]
- עבור $-\infty<t<\frac12$: [מעגל $tu(t)$ עם דיודה כנתק]; $i_s(t)=t\,u(t):=0,\ t<0$
- (מסגרת אדומה) $v_c(0)=v_c(-\infty)=\frac12$ (V); $v_c(t)=\frac12u\left(-t+\frac12\right)$
- ברגע $t=\frac12$ sec → עבור $\frac12<t<\infty$: [מעגל $tu(t)$ עם דיודה כקצר]; $i_s(t)=t\,u(t):=t,\ t\ge0$; $v_c\left(\frac12^-\right)\overset?=v_c\left(\frac12^+\right)$
- $\begin{cases}\dot v_c+\frac1\tau v_c=\frac{r(t)}C,&t\ge\frac12\\v_c\left(t=\frac12\right)=\frac12\ (V)\end{cases}$
- תזכורת: עבור דיודה אידיאלית: [אופיין קצר/נתק]

## שקף 45 - תרגיל - NLTI Circuit
2) (המשך) עבור $t\ge\frac12$: D בקצר (רכיב LTI) ניתן להתייחס לפתרון של מע' LTI רגילה בתחום הזמן.
- $\begin{cases}\dot v_c+v_c=t,&t\ge\frac12\\v_c\left(t=\frac12\right)=0\end{cases}$ [כך כתוב: כאן ת"ה $0$, ובשקף 44 $\frac12$]
- נרצה רק את תרומת המקור לתגובת מתח הקבל: $ramp(t)=ZSR_0[r(t)]$
- $v_c(t)=v_h(t)+v_p(t),\ t\ge\frac12$; $\dot v_h+v_h=0\Rightarrow v_h(t)=K_0e^{-(t-\frac12)/\tau}$; $\dot v_p+v_p=t$, $v_p(t)=K_1t+K_2$ ($v_p$ תמיד יתנהג כמו האילוץ)
- $K_1+(K_1t+K_2)=t\Rightarrow\begin{cases}K_1=1\\K_1+K_2=0\Rightarrow K_2=-1\end{cases}$
- $v_c(t)=K_0e^{-(t-\frac12)}+t-1,\ t\ge\frac12$; $v_c\left(t=\frac12\right)=0\Rightarrow K_0e^0+\frac12-1=0\Rightarrow K_0=\frac12$
- (מסגרת כחולה) $v_{ramp}(t)=\begin{cases}0,&t<\frac12\\\frac12e^{-(t-\frac12)}+t-1,&t\ge\frac12\end{cases}=\left[\frac12e^{-(t-\frac12)}+t-1\right]u\left(t-\frac12\right)$

## שקף 46 - תרגיל - NLTI Circuit
3) האם מתקיים $\frac d{dt}v_{ramp}(t)=v_{step}(t)$? נמקו.
- $v_{step}(t)=\begin{cases}0,&t<0\\1-e^{-t},&t\ge0\end{cases}=(1-e^{-t})u(t)$
- $v_{ramp}(t)=\begin{cases}0,&t<\frac12\\\frac12e^{-(t-\frac12)}+t-1,&t\ge\frac12\end{cases}=\left[\frac12e^{-(t-\frac12)}+t-1\right]u\left(t-\frac12\right)$
- (מסגרת אדומה) $\frac d{dt}v_{ramp}(t)\ne v_{step}(t)$
- [מעגל: $i_s$, $R$, $D$, $C$]

## שקף 47 - תרגיל - NLTI Circuit
4) חזרו על סעיפים 1 ו-2 כאשר עתה ידוע $v_c(0)=0$. 5) האם עכשיו, תחת ההנחה $v_c(0)=0$, מתקיים השוויון בסעיף 3? נמקו.
- $v_{c,step}(t)=\begin{cases}0,&t<0\\1-e^{-t},&t\ge0\end{cases}=(1-e^{-t})u(t)$
- $v_{c,ramp}(t)=\begin{cases}0,&t<0\\e^{-t}+t-1,&t\ge0\end{cases}=(e^{-t}+t-1)u(t)$
- LTI System $\forall t$: (מסגרת אדומה) $\frac d{dt}v_{ramp}(t)=v_{step}(t)$
- [מעגל עם $v_c(0)=0$ → (LTI System $\forall t$) → מעגל בלי הדיודה: $i_s$, $R$, $C$]
- D תמיד בקצר (רכיב LTI) - ניתן להתייחס לפתרון של מע' LTI רגילה (כאילו שאין דיודה) עם ת"ה אפס (רק ZSR).
- [אופיין דיודה אידיאלית: קצר $v_d=0$, נתק $i_d=0$]
