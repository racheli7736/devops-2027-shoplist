# שיעור 9 — תשובות

## 1. למה ה-pipeline ב-GitHub לא יכול להריץ helm upgrade על ה-cluster שלי?
ה-pipeline רץ על מחשב של GitHub באינטרנט, וה-cluster שלי רץ ב-Docker Desktop על המחשב שלי בבית. אין לו כתובת באינטרנט, אז GitHub פשוט לא יכול להגיע אליו. וגם אם היה אפשר, הייתי צריכה לפתוח פורט ולשמור מפתח ל-cluster ב-GitHub, וזה לא בטוח. ב-GitOps ההפך: Argo CD יושב בתוך ה-cluster ויוצא החוצה ל-Git, ויציאה החוצה תמיד מותרת.

## 2. מה ההבדל בין Sync status ל-Health status?
‏Sync בודק אם מה שרץ ב-cluster זהה למה שכתוב ב-Git (Synced או OutOfSync). ‏Health בודק אם מה שרץ באמת עובד (Healthy, Progressing, Degraded). דוגמה ל-Synced וגם Degraded: כתבתי ב-Git תגית של image שלא קיים ב-ghcr.io. Argo CD מתקין בדיוק מה שכתוב, אז זה Synced, אבל ה-pod נתקע ב-ImagePullBackOff, אז זה Degraded.

## 3. למה helm list -n shop ריק, למרות ש-ShopList רץ?
כי Argo CD לא מריץ helm install. הוא משתמש ב-Helm רק כדי לייצר YAML (helm template), ואז מתקין את ה-YAML בעצמו עם kubectl apply. ‏helm list מראה רק releases ש-Helm עצמו התקין, ולכן הוא לא רואה כלום.

## 4. מה היה קורה בד4 בלי selfHeal?
ה-scale ל-4 היה נשאר, ו-stats היה רץ עם 4 pods למרות שב-Git כתוב 2. ‏Argo CD היה מסמן את האפליקציה OutOfSync ומחכה שמישהי תלחץ SYNC, אבל לא היה מתקן לבד. כלומר היה לנו סחף (drift), בדיוק הבעיה ש-GitOps אמור למנוע.

## 5. למה חוזרים אחורה עם git revert, ולא עם helm rollback או הכפתור ב-Argo CD?
כי Git הוא מקור האמת. אם מחזירות אחורה רק את ה-cluster, ב-Git עדיין כתובה הגרסה החדשה, ו-selfHeal יחזיר אותה תוך שניות. ‏git revert יוצר commit חדש שמבטל את השינוי, כך שגם Git וגם ה-cluster חוזרים, ונשאר תיעוד של מי החזירה, מתי ולמה.

## 6. ה-job של deploy עושה push לריפו. למה זה לא מפעיל את ה-pipeline שוב, בלולאה?
כי ה-push נעשה עם GITHUB_TOKEN, ו-GitHub מחליט במכוון ש-push שנעשה עם הטוקן הזה לא מפעיל ריצה חדשה של workflows. ככה אין לולאה אינסופית של push, ריצה, deploy, push. (ב-GitLab זה לא ככה, ושם צריך להוסיף ‎-o ci.skip.)

## 7. למה ה-job של deploy צריך needs: build? מה היה קורה בלעדיו?
‏deploy כותב ל-Git את התגית החדשה, ו-Argo CD מיד מנסה להתקין אותה. בלי needs: build, ה-deploy היה רץ במקביל ל-build, והתגית הייתה נכתבת לפני שה-images בכלל עלו ל-ghcr.io. אז ה-pods היו נתקעים ב-ImagePullBackOff, כי ה-image עוד לא קיים. וגם אם ה-build נכשל, תגית של image שלא נבנה הייתה נכנסת ל-Git.

## 8. מישהי בצוות שואלת: "מה רץ עכשיו ב-cluster?". איך אעני, בלי kubectl?
מסתכלות ב-Git: בקובץ helm/shoplist/values-registry.yaml כתובה התגית שרצה עכשיו, וה-commit האחרון בשם Deploy אומר איזו גרסה הותקנה ומתי. כי ב-GitOps מה שרץ ב-cluster הוא בדיוק מה שכתוב ב-Git. אפשר גם להיכנס לאתר של Argo CD ולראות Synced ל-commit מסוים, וב-HISTORY AND ROLLBACK את כל ההיסטוריה.
