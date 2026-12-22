[[Rhygen Server]]

ID - FA0F8800

```sh
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add FA0F8800 --name "New logger 1" --firmware vnext --site "New, No-Site" \
  --out ~/login-FA0F8800.json
```
PASSWORD - f27d6ff3a2d33d43fafd6abe66f09839
```sh
git add devices.yaml
git commit -m "chore(broker): add bench logger FA0F8800"
git push -u origin HEAD
gh pr create --fill
```

---

ID - A230DDBA

```sh
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add A230DDBA --name "New logger 2" --firmware vnext --site "New, No-Site" \
  --out ~/login-A230DDBA.json
```
PASSWORD - 0d6e959272ad9bb97e7405f92a989081
```sh
git add devices.yaml
git commit -m "chore(broker): add bench logger A230DDBA"
git push -u origin HEAD
gh pr create --fill
```

---

ID - D35BF7C1
```sh
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add D35BF7C1 --name "New logger 3" --firmware vnext --site "New, No-Site" \
  --out ~/login-D35BF7C1.json
```
PASSWORD -  080dc02743d0f39fc0709e966c2f1f46
```sh
git add devices.yaml
git commit -m "chore(broker): add bench logger D35BF7C1"
git push -u origin HEAD
gh pr create --fill
```

---

ID -  3895C2B7
```sh
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 3895C2B7 --name "New logger 4" --firmware vnext --site "New, No-Site" \
  --out ~/login-3895C2B7.json
```
PASSWORD -   c757e4862811bf9810902e11125edb0c
```sh
git add devices.yaml
git commit -m "chore(broker): add bench logger 3895C2B7"
git push -u origin HEAD
gh pr create --fill
```

---
ID -  6D4DE74D
```sh
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 6D4DE74D --name "New logger 5" --firmware vnext --site "New, No-Site" \
  --out ~/login-6D4DE74D.json
```
PASSWORD -   9ed34805b8862e683d3546a3279bfea9
```sh
git add devices.yaml
git commit -m "chore(broker): add bench logger 6D4DE74D"
git push -u origin HEAD
gh pr create --fill
```

---

| Device name | IMEI            |     | Default SIM/ICCID/NUM |
| ----------- | --------------- | --- | --------------------- |
| FA0F8800    | 863514054215005 |     | 89911025034058087604  |
| A230DDBA    | 863514053773095 |     | 89911025034058087588  |
| D35BF7C1    | 863514055134825 |     | 89911025034058087570  |
| 3895C2B7    |                 |     | 89911025034058087596  |
| 6D4DE74D    |                 |     | 89911025034058087554  |
