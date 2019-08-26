프로젝트의 구조를 정리한 문서입니다. 자유롭게 수정 및 업데이트해주시기 바랍니다.

## Overview
GUI에서는 트리 구조를 이용하여 하위 시스템들을 관리합니다. 트리 구조는 현재 아래와 같습니다.

```
MODEL_TREE(app.py)
├ LOGISTIC_TREE(model/__init__.py)
│ ├ SIMPLE_LOGISTIC_TREE
│ └ MULTILAYER_LOGISTIC_TREE
├ VGG_TREE(model/__init__.py)
│ ├ VGG16_TREE
│ └ VGG19_TREE
└ Xception_TREE(model/__init__.py)

MobileNet_TREE


DATASET_TREE(generator)(app.py)
└ IMAGE_CLASSIFICATION_TREE

```





## model

모델들은 기본적으로 test.py, train.py, build.py 파일을 각각 가지고 있습니다.

- **build.py** - 모델의 구조가 구현되어 있습니다.
- **train.py** - 모델의 학습을 시작합니다
- **test.py** - 모델을 테스트할 수 있습니다.

하위 모델들은 거기에 더해 아래의 파일을 가질 수 있습니다.

- **compile_.py** - 모델의 옵티마이저, 손실함수 등을 결정합니다. test.py에서 사용합니다.
- **optimizer.py** - 적절한 옵티마이저를 찾아줍니다. compile_.py에서 사용합니다.



### simple_logistic

```python
model.add(Reshape([args.input_dim], input_shape=DEFAULT_INPUT_SHAPE))
model.add(Dense(args.output_dim, activation="softmax"))
```
단일 fully-connected layer로 이루어진 모델입니다. 

### multilayer_logistic

```python
model.add(Dense(total_nodes[1], input_dim=total_nodes[0],
                activation=activations[0],
                kernel_initializer=args.initializer,
                name='dense_0',
               ),
         )

for i in range(len(total_nodes[2:])):
    model.add(Dense(total_nodes[i], input_dim=args.input_dim,
                    activation=args.activation,
                    kernel_initializer=args.initializer,
                    name='dense_%d' % (i+1),
                   ))
```

여러 층의  fully-connected layer로 이루어진 모델입니다.

### vgg16

Keras에 포함되어있는 Pre-trained 된 VGG16 모델입니다. VGG에 대한 설명은 [여기][VGG_explain]를 참고하시기 바랍니다.

### vgg19

Keras에 포함되어있는 Pre-trained 된 VGG19 모델입니다.

### Xception

Keras에 포함되어있는 Pre-trained 된 Xception모델입니다. 자세한 설명은 [여기][Xception_explain]를 참고해주시길 바랍니다.

### MobileNet

Keras에 포함되어있는 Pre-trained 된 Xception모델입니다. 자세한 설명은 [여기][MobileNet_explain]를 참고해주시길 바랍니다.




## dataset

cifa10과 mnist 데이터셋이 있습니다.




## generator
학습에 사용할 수 있도록 데이터를 생성합니다. 아직 코드가 완전하지 않은 것으로 보입니다.
### image_classification
#### image_preprocess
Keras의 preprocessing을 이용하여 이미지 데이터를 신경망에 넣을 수 있도록 처리합니다.



## gui
GUI를 처리합니다. wxpython을 사용합니다.

### frame

wxpython을 이용하여 창을 생성하고 분할한 뒤 각 요소를 위치에 맞게 집어넣습니다. notebook을 사용합니다.


### notebook

메인 창에 들어갈 여러 탭을 구성합니다.


### run

UI로 결정한 작업(모델 학습, 테스트 등)을 실행합니다. 더이상 사용하지 않는 코드이므로 삭제해야 합니다.

```python
# TODO
# from model.resnet import RES
# from model.lstm import LSTM
# from model.gru import GRU
# from model.lstm import AELSTM
```

### tree_tree

UI로 트리를 확장/축소하고 요소를 선택하기 위한 UI요소를 작성합니다.



## simple_keras

새 기능들을 구현해보고 검증하기 위한 폴더입니다. 



## utils

프로젝트에 필요한 다양한 기능을 제공합니다.










[VGG_explain]: https://datascienceschool.net/view-notebook/47c57f9446224af08f13e1f3b00a774e/

[Xception_explain]: https://datascienceschool.net/view-notebook/0faaf59e0fcd455f92c1b9a1107958c4/

[MobileNet_explain]: https://datascienceschool.net/view-notebook/b00919dbda7246f697931e1d65a5e500/

