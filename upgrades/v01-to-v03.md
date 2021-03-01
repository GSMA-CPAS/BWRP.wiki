# Upgrade from v0.1 to v0.3

## Files

* [hybrid_v0.3.tar.gz](hybrid_v0.3.tar.gz)
* [blockchain-adapter-pod.yaml](blockchain-adapter-pod.yaml)
* [common-adapter-pod.yaml](common-adapter-pod.yaml)
* [webapp-pod.yaml](webapp-pod.yaml)

## Instructions 

1. Install and approve for your organisation chaincode `hybric_v0.3`. Packageed chaincode `hybrid_v0.3.tar.gz` is provided here.
   
2. Edit `setup.cfg` file. Rename `env` vars and change the name of the chaincode:
    
    2.1. change the name of chaincode: `CFG_CHAINCODE_NAME=hybrid` to become: `CFG_CHAINCODE_NAME=hybrid_v03`

    2.2. Edit lines:
    ```
    # For common-adapter
    CFG_MONGO_ROOT
    CFG_MONGO_ROOTPW
    CFG_MONGO_USER
    CFG_MONGO_USERPW
    ```
    to become:
    ```
    # For common-adapter
    CFG_COMMON_ADAPTER_MONGO_ROOT
    CFG_COMMON_ADAPTER_MONGO_ROOTPW
    CFG_COMMON_ADAPTER_MONGO_USER
    CFG_COMMON_ADAPTER_MONGO_USERPW
    ```

3. Replace in `template/kubernetes/` directory files, provided here:
* `blockchain-adapter-pod.yaml`
* `webapp-pod.yaml`
* `common-adapter-pod.yaml`
  
4. Run `./scripts/prepare_templates.sh`
   
5. Apply deployment files  (`kubectl apply -f <file>`):
* `deployment/kubernetes/common-adapter-pod.yaml`
* `deployment/kubernetes/webapp-pod.yaml`
  
6. Redeploy Blockchain Adapter
   
    6.1. Edit file `deployment/config/ccp/<YOUR_ORG_NAME>.json` line:
    `"contractID": "hybrid"` to become: `"contractID": "hybrid_v03"`

    6.2. Upload new ccp file with: 
    ```
    kubectl cp deployment/config/ccp/<YOUR_ORG_NAME>.json fabric-tools:/mnt/data/CCP/<YOUR_ORG_NAME>.json
    ```

    6.3 Apply deployment file:
    ```
    kubectl apply -f deployment/kubernetes/blockchain-adapter-pod.yaml
    ```
