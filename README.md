Мои заметки по Talos OS

## Создание секретов

```bash
talosctl gen secrets -o secrets.yaml
```

## Генерация конфигурации Talos для кластера

```bash
talosctl gen config --with-secrets secrets.yaml main-cluster https://192.168.111.45:6443 --config-patch @patch.yaml --force
```

## Генерация конфигурации Talos для узлов

```bash
talosctl machineconfig patch controlplane.yaml --patch @cp0.patch --output cp0.yaml
talosctl machineconfig patch controlplane.yaml --patch @cp1.patch --output cp1.yaml
talosctl machineconfig patch controlplane.yaml --patch @cp2.patch --output cp2.yaml
talosctl machineconfig patch worker.yaml --patch @worker0.patch --output worker0.yaml
talosctl machineconfig patch worker.yaml --patch @worker1.patch --output worker1.yaml
talosctl machineconfig patch worker.yaml --patch @worker2.patch --output worker2.yaml
```

## Применение конфигурации Talos на узлах

```bash
talosctl apply-config --insecure -n 192.168.111.245 --file ./cp0.yaml
talosctl apply-config --insecure -n 192.168.111.246 --file ./cp1.yaml
talosctl apply-config --insecure -n 192.168.111.247 --file ./cp2.yaml
talosctl apply-config --insecure -n 192.168.111.65 --file ./worker0.yaml
talosctl apply-config --insecure -n 192.168.111.63 --file ./worker1.yaml
talosctl apply-config --insecure -n 192.168.111.62 --file ./worker2.yaml
```

## Инициализация Talos кластера

```bash
talosctl bootstrap --nodes 192.168.111.45 --endpoints 192.168.111.45 --talosconfig=./talosconfig
```

## Обновление kubeconfig для Talos

```bash
talosctl kubeconfig ~/.kube/config --nodes 192.168.111.45 --endpoints 192.168.111.45 --talosconfig ./talosconfig
```

## Применение конфигурации Talos на узлах (с указанием TalosConfig)

```bash
talosctl apply-config --talosconfig ./talosconfig -n 192.168.111.245 --file ./cp0.yaml -e 192.168.111.245
talosctl apply-config --talosconfig ./talosconfig -n 192.168.111.246 --file ./cp1.yaml -e 192.168.111.246
talosctl apply-config --talosconfig ./talosconfig -n 192.168.111.247 --file ./cp2.yaml -e 192.168.111.247
talosctl apply-config --talosconfig ./talosconfig -n 192.168.111.65 --file ./worker0.yaml -e 192.168.111.65
talosctl apply-config --talosconfig ./talosconfig -n 192.168.111.63 --file ./worker1.yaml -e 192.168.111.63
```

## Обновление K8s на узлах

```bash
talosctl --nodes 192.168.111.245 upgrade-k8s --to 1.33.3
```

## Сброс конфигурации Talos на узлах

```bash
talosctl reset --talosconfig ./talosconfig --nodes <IP> --graceful=false
```
