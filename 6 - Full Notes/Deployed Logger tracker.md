[[Rhygen Server]]


## CSN Logger 1

DEVICE ID - 4A015DC6
PASSWORD - 6075c4c92650a682da13000162a3d404
IOT SIM NUMBER - 89911025034058087711
```
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 4A015DC6 --name "CSN_Logger_1" --firmware vnext --site "Bench, office" \
  --out ~/login-4A015DC6.json
```


## CSN Logger 2
DEVICE ID - 877A0F2C
PASSWORD - 5787bcf2ff4599d912d66bb9180b5d95
IOT SIM NUMBER - 89911025034058087679
```
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 877A0F2C --name "CSN_Logger_2" --firmware vnext --site "Bench, office" \
  --out ~/login-877A0F2C.json
```

## CSN Logger 3
DEVICE ID - 4F0B1047
PASSWORD - e7fb65d46f4a9e16ff7d0139f6cf5861
IOT SIM NUMBER - 89911025034058087695
```
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 877A0F2C --name "CSN_Logger_3" --firmware vnext --site "Bench, office" \
  --out ~/login-4F0B1047.json
```


## Satara Logger 1
DEVICE ID - 3A6C6474
PASSWORD - 104317e156ef75e41af70c9cf3a0a7c0
IOT SIM NUMBER - 89911025034058087661
```
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 3A6C6474 --name "Satara_Logger_1" --firmware vnext --site "Bench, office" \
  --out ~/login-3A6C6474.json
```


git add devices.yaml
git commit -m "chore(broker): add field logger 3A6C6474"
git push -u origin HEAD
gh pr create --fill
