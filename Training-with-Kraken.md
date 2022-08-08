## Training Kraken

The training is based on an existing model, see https://github.com/UB-Mannheim/reichsanzeiger-gt/wiki/Training-with-Kraken.

```
# Get all images.
for xml in */*/*.xml */*/*/*.xml; do dir=$(dirname $xml); img=$(grep imageFilename $xml | sed s/.*imageFilename=.// | sed s/jpg.*/jpg/); url=$(grep externalRef $xml | sed s/.*externalRef=.// | sed s/jpg.*/jpg/); echo $img $url; (cd $dir && curl -sS -o $img $url); done

nice ketos train -f page -i ../reichsanzeiger-gt/reichsanzeiger_best.mlmodel -o digitue -d cuda:0 --lag 10 -r 0.0001 -B 1 -w 0 --resize add */*/*.xml */*/*/*.xml
WARNING:root:Torch version 1.13.0.dev20220803+cu113 has not been tested with coremltools. You may run into unexpected errors. Torch 1.10.2 is the most recent version that has been tested.
[08/08/22 07:46:19] WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
[08/08/22 07:46:20] WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
                    WARNING  Text line "" is empty after transformations                                                                                                                                  train.py:351
Trainer already configured with model summary callbacks: [<class 'pytorch_lightning.callbacks.rich_model_summary.RichModelSummary'>]. Skipping setting a default `ModelSummary` callback.
GPU available: True, used: True
TPU available: False, using: 0 TPU cores
IPU available: False, using: 0 IPUs
HPU available: False, using: 0 HPUs
`Trainer(val_check_interval=1.0)` was configured so validation will run at the end of the training epoch..
LOCAL_RANK: 0 - CUDA_VISIBLE_DEVICES: [0]
┏━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━┓
┃    ┃ Name      ┃ Type                     ┃ Params ┃
┡━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━┩
│ 0  │ net       │ MultiParamSequential     │  4.1 M │
│ 1  │ net.C_0   │ ActConv2D                │  1.3 K │
│ 2  │ net.Do_1  │ Dropout                  │      0 │
│ 3  │ net.Mp_2  │ MaxPool                  │      0 │
│ 4  │ net.C_3   │ ActConv2D                │ 40.0 K │
│ 5  │ net.Do_4  │ Dropout                  │      0 │
│ 6  │ net.Mp_5  │ MaxPool                  │      0 │
│ 7  │ net.C_6   │ ActConv2D                │ 55.4 K │
│ 8  │ net.Do_7  │ Dropout                  │      0 │
│ 9  │ net.Mp_8  │ MaxPool                  │      0 │
│ 10 │ net.C_9   │ ActConv2D                │  110 K │
│ 11 │ net.Do_10 │ Dropout                  │      0 │
│ 12 │ net.S_11  │ Reshape                  │      0 │
│ 13 │ net.L_12  │ TransposedSummarizingRNN │  1.9 M │
│ 14 │ net.Do_13 │ Dropout                  │      0 │
│ 15 │ net.L_14  │ TransposedSummarizingRNN │  963 K │
│ 16 │ net.Do_15 │ Dropout                  │      0 │
│ 17 │ net.L_16  │ TransposedSummarizingRNN │  963 K │
│ 18 │ net.Do_17 │ Dropout                  │      0 │
│ 19 │ net.O_18  │ LinSoftmax               │  100 K │
└────┴───────────┴──────────────────────────┴────────┘
Trainable params: 4.1 M                                                                                                                                                                                               
Non-trainable params: 0                                                                                                                                                                                               
Total params: 4.1 M                                                                                                                                                                                                   
Total estimated model params size (MB): 16                                                                                                                                                                            
stage 0/∞  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 58/7071 0:21:55 0:00:11  early_stopping: 0/10 -inf
```
