Introdução
==========
Entendimento dos conceitos básicos de uma aplicação simples para o Kinect usando o Ambiente de Desenvolvimento Visual Studio 2012 ou superior.

Vamos inicialmente falar um pouco sobre e Kinect e suas características.

##Kinect
------
Os elementos fundamentais do Sensor Kinect são: Câmera de Cor, nomeada Color; Profundidade, Depth; Rastreamento de um Corpo, Body.

####Color
Color está disponível em RGBA, GBRA ou YUV2 em 1920x1080.
Os Frames por Segundo para os dados de Color é lightsensitive, ou seja, sensível a luz, e rudez automaticamente o FPS quando há muita luz.

* Resolução: 1920x1080
* Campo de Visão: +/- 85°(H), +/-55°(V)    
* Frames por Segundo: 15 fps - 30 fps

####Depth
* Resolução: 512x424
* Campo de Visão: +/- 70°(H), +/-60°(V)
* Frames por Segundo: 30 fps

####Body
É capaz de rastrear até 6 pessoas inteiras com 25 articulações cada.

![](https://github.com/JuliaOli/BodyCapture/blob/master/Images/body_v2.png)

* Rastreamento de mão: Cada mão de um corpo tem uma indicação de que estado ele se encontra, Aberto, Fechado;
* Atividades: Indicação se a emoção facial do usuário é, olho esquerdo fechado, a boca aberta, etc;
* Inclinação: Indicação se o usuário está se inclinando para a esquerda ou direita;
* Aparência: Diz mais sobre o usuário se ele/ela está usando óculos;
* Expressões: Expressão da pessoa atual, se feliz ou neutro;
* Engajado: Indicação se o usuário está olhando para o sensor ou não.

##Exemplo simples
---------------

####Preparando

1. Abra o Visual Studio 2012 ou superior e crie um novo projeto em um diretório que você pode acessar. Clique em "File> New> Project" e selecione a template "WPF Application" Windows em C#. Nomeei  o projeto. Em seguida, clique em "OK" para criar o projeto

![Novo Projeto](https://github.com/JuliaOli/BodyCapture/blob/master/Images/NovoProjetoVS2015.png)

2. Sertifique-se de ter baixado o Kinect SDK 2.0

3. No "Solution Explorer", clique com botão direito em "References" e clique em "Add Reference..." para abrir o Gerenciador de referências.

![Solucion Explorer](https://github.com/JuliaOli/BodyCapture/blob/master/Images/Solucion%20Explorer.png)

4. No Gerenciador de referências:
* Pesquise por kinect
* Marque "Microsoft.Kinect" e "Microsoft.Kinect.Tools" 
* Clique em "OK" para adicionar as referências ao Projeto.

![Reference Manager](https://github.com/JuliaOli/BodyCapture/blob/master/Images/Reference%20Manager.png)

5. Chame as referencias:
Na primeira linha do Arquivo MainWindows.xaml.cs coloque "using Microsoft.Kinect;" e na segunda, "using Microsoft.Kinect.Tools;"

6. Algumas Classes de aplicações Kinect 2.0 são compatíveis apenas com a arquitetura x64. Esta dependência da biblioteca Kinect 2.0 significa que você deve alterar a configuração do projeto para x64 em vez do atualmente definido "Any CPU".

* Clique "Build" no menu, em seguida," Configuration Manager..."

![Configuration Manager](https://github.com/JuliaOli/BodyCapture/blob/master/Images/Configuration%20Manager.png)

* Em "Active solution platform" selecione x64. Caso não tem selecione "<New...>"
* Clique em 'Close'

* Abra as propriedades do projeto com o botão direito no projeto "NomesDoSeuProjeto" no Gerenciador de soluções, em seguida, clicando em "Properties".
* Clique em "Build", guia do lado esquerdo, em seguida, ao lado "Platform" selecione "x64" na lista suspensa.

7. Execute o Projeto clicando na Seta Verde na Barra de Ferramentas.

![Start](https://github.com/JuliaOli/BodyCapture/blob/master/Images/Start.png)

* Não deverá apresentar erros.
* Uma tela branca deve aparecer.
* Feche a tela Branca.

####Programando

No Construtor da nossa Classe, vamos chamar um Método, "InitializeKinect".

```c#
public MainWindow()
{
    InitializeComponent();

    // Inicia Kinect
    InitializeKinect();
}
```

Neste método, vamos obter o KinectSensor padrão que representa o nosso sensor e abrirá o sensor para utilização, se houver um sensor padrão. Depois disso, vamos chamar quatro novos métodos para inicializar os fluxos básicos.


```c#
private KinectSensor _kinect = null;

//Conecta com o Kinect
private void InitializeKinect()
{
    // Pega o primeiro Kinect Conectado
    _kinect = KinectSensor.GetDefault();

    if (_kinect == null) return;

    // Inicia a conecção
    _kinect.Open();

    // Inicia Camera
    InitializeCamera();

    // Inicia Depth
    InitializeDepth();

    // Inicia Body
    InitializeBody();
}
```

Vamos adicionar ao Construtor um manipulador de eventos de encerramento, onde vamos fechar a conexão, se necessário.

```c#
public MainWindow()
{
    ...
 
    //Fecha a conexão com o Kinect quando o app for fechado
    Closing += OnClosing;
}
 
private void OnClosing(object sender, System.ComponentModel.CancelEventArgs e)
{
    // Fecha o Kinect
    if (_kinect != null) _kinect.Close();
}
```

Para podermos visualizar na tela as imagens precisamos de alguns componentes para ligarmos ao Kinect que serve como fonte de imagem.
Nosso arquivo MainWindow.xaml ficará assim:

```xml
<Grid Background="White" >
	
    <Image x:Name="CameraImage" 
                   Width="960" Height="540"/>

    <Image x:Name="DepthImage" 
    			   Width="653" Height="540"/>

    <Canvas x:Name="SkeletonCanvas" 
                    Width="960" Height="540"/>

</Grid>
```



#####1. Visualizando a Câmera
Para visualizar a Câmera, precisamos de algumas variáveis

```c#
//Tamanho do "RGB pixel" no bitmap
private readonly int _bytePerPixel = (PixelFormats.Bgr32.BitsPerPixel + 7) / 8;
//Leitor de frames para visualização na tela - Câmera
private ColorFrameReader _colorReader = null;

//Array das cores dos pixels
private byte[] _colorPixels = null;


//Convertida para Imagem  
private WriteableBitmap _colorBitmap = null;
```

Podemos agora usar essas variáveis ​​para inicializar a nossa câmara, verificando primeiro se o sensor foi encontrado. Depois disso, vamos solicitar os metadados para o CoalorFrameSource de nosso sensor como um FrameDescription -object. Usaremos esta descrição para alocar o nosso conjunto de pixels com base nas dimensões da saída de cores e a quantidade de bytes por pixel.

_colorReader irá representar nossa ColorFrameReader que está vinculado ao ColorFrameSource que vamos ligar para o FrameArrived-event. A última coisa que precisa para inicializar é a nossa WriteableBitmap que irá utilizar para reescrever os nossos dados de cor. Este WriteableBitmap será ligada à fonte de nosso controle de imagem.

```c#
private void InitializeCamera()
{

    if (_kinect == null) return;

    //Pega a descrição da câmera com a "coloroutput"
    FrameDescription cameraDesc = _kinect.ColorFrameSource.FrameDescription;

    //Obtém o leitor de frames para "Color"
    _colorReader = _kinect.ColorFrameSource.OpenReader();

    //Aloca um array de pixels
    _colorPixels = new byte[cameraDesc.Width * cameraDesc.Height * _bytePerPixel];

    //Cria um novo WriteableBitmap
    _colorBitmap = new WriteableBitmap(cameraDesc.Width, cameraDesc.Height, 96, 96, PixelFormats.Pbgra32, null);

    // Saída na Tela
    CameraImage.Source = _colorBitmap;

    // Liga os Eventos
    _colorReader.FrameArrived += OnColorFrameArrived;

}
```

Cada FrameArrived-evento devem ser processados ​​o mesmo para todos os tipos de dados - Você ganha um FrameReference das EventArgs que você pode usar para obter o quadro correspondente usando a AcquireFrame -Método.

Em nosso cenário, isso significa que vamos recuperar o FrameReference dos ColorFrameArrivedEventArgs e usar isso para adquirir o ColorFrame.

No primeiro, verifique se o tamanho é o mesmo com base na FrameDescription. Depois que verificar o que o ColorImageFormat bruto é de nossa estrutura e copiar a matéria se é ColorImageFormat.Bgra, se não vamos copiar os dados do quadro convertidos para a nossa produção.

Por último, mas não menos importante, nós escrevemos o conjunto de pixels para a nossa WriteableBitmap e nosso controle de imagem será atualizado automaticamente!

```c#
private void OnColorFrameArrived(object sender, ColorFrameArrivedEventArgs e)
{


    //Obtem a referência da cor do frame
    ColorFrameReference colorRef = e.FrameReference;

    if (colorRef == null) return;

    // Adquire frame para uma referência específica
    ColorFrame frame = colorRef.AcquireFrame();

    //É possível que pulemos um frame ou que ele já não exista mais
    if (frame == null) return;

    using (frame)
    {
        //Obtem a descrição do frame
        FrameDescription frameDesc = frame.FrameDescription;

        //Verifica se a largura/altura correspondem
        if (frameDesc.Width == _colorBitmap.PixelWidth && frameDesc.Height == _colorBitmap.PixelHeight)
        {
            //Copia as informações para o array baseado no formato da imagem
            if (frame.RawColorImageFormat == ColorImageFormat.Bgra)
            {
                frame.CopyRawFrameDataToArray(_colorPixels);
            }
            else
            {
                frame.CopyConvertedFrameDataToArray(_colorPixels, ColorImageFormat.Bgra);
            }

            //Copia a saída para o Bitmap
            _colorBitmap.WritePixels(
                new Int32Rect(0, 0, frameDesc.Width, frameDesc.Height),
                _colorPixels,
                frameDesc.Width * _bytePerPixel,
                0);
        }

    }

}
```

#####2. Visualizando Depth
Para visualizarmos Depth também precisamos de algumas variáveis.

```c#
//Leitor de frames para visualização na tela - Câmera
private DepthFrameReader _depthReader = null;

//Array de profundidades
private ushort[] _depthData = null;

// Profundidade convertida para pixels
private byte[] _depthPixels = null;

// Convertida para Imagem
private WriteableBitmap _depthBitmap = null;
```

Este método é muito simular como a inicialização do sensor de cor, mas ao lado de um _depthPixels que irá realizar a nossa matriz de pixels que alocar uma matriz de ushort que irá realizar os valores de profundidade para cada pixel.

```c#
private void InitializeDepth()
{

    if (_kinect == null) return;

    //Pega a descrição da câmera com a "coloroutput"
    FrameDescription desc = _kinect.DepthFrameSource.FrameDescription;

    //Obtem o leitor de frames para Deprh
    _depthReader = _kinect.DepthFrameSource.OpenReader();

    // Alocar o Array de Depth
    _depthData = new ushort[desc.Width * desc.Height];

    //Aloca um array de pixels
    _depthPixels = new byte[desc.Width * desc.Height * _bytePerPixel];

    //Cria um novo WriteableBitmap            
    _depthBitmap = new WriteableBitmap(desc.Width, desc.Height, 96, 96, PixelFormats.Bgr32, null);

    // Saída na Tela
    DepthImage.Source = _depthBitmap;

    // Liga os Eventos
    _depthReader.FrameArrived += OnDepthFrameArrived;
}
```

Depois que adquirimos nossa DepthFrame vamos primeiro validar nossos dados onde depois vamos copiar os dados de profundidade para a nossa matriz _depthData. Em seguida, vamos salvar o mínimo e máxima distância de confiança a partir do quadro e podemos começar a visualizar a distância.

Vamos percorrer o conjunto de dados de profundidade e atribuir valores específicos para os valores de pixels de profundidade.

Como você pode ver, isso será feito durante os três primeiros bytes e o quarto será ignorado, isso porque estamos em um cenário BGRA e nós não queremos atribuir um valor para o canal alfa.

Se a distância é 0 queremos representar isso com um valor amarelo, se for out-of-bound (provavelmente nunca), vermelho.

No último cenário, estamos lidando com dados "válidos" e queremos visualizá-lo em ondas de 250 mmm.

```c#
private void OnDepthFrameArrived(object sender, DepthFrameArrivedEventArgs e)
{

    DepthFrameReference refer = e.FrameReference;

    if (refer == null) return;

    DepthFrame frame = refer.AcquireFrame();

    if (frame == null) return;

    using (frame)
    {
        FrameDescription frameDesc = frame.FrameDescription;

        if (((frameDesc.Width * frameDesc.Height) == _depthData.Length) && (frameDesc.Width == _depthBitmap.PixelWidth) && (frameDesc.Height == _depthBitmap.PixelHeight))
        {
            // Copia os Depth Frames para um Array
            frame.CopyFrameDataToArray(_depthData);

            // Pega os min & max depth
            ushort minDepth = frame.DepthMinReliableDistance;
            ushort maxDepth = frame.DepthMaxReliableDistance;


            // Percorrendo o array e ajustando as cores
            int colorPixelIndex = 0;
            for (int i = 0; i < _depthData.Length; ++i)
            {
                // Pega o valor da profundidade
                ushort depth = _depthData[i];

                if (depth == 0)
                {
                    _depthPixels[colorPixelIndex++] = 41;
                    _depthPixels[colorPixelIndex++] = 239;
                    _depthPixels[colorPixelIndex++] = 242;
                }
                else if (depth < minDepth || depth > maxDepth)
                {
                    _depthPixels[colorPixelIndex++] = 25;
                    _depthPixels[colorPixelIndex++] = 0;
                    _depthPixels[colorPixelIndex++] = 255;
                }
                else
                {
                    double gray = (Math.Floor((double)depth / 250) * 12.75);

                    _depthPixels[colorPixelIndex++] = (byte)gray;
                    _depthPixels[colorPixelIndex++] = (byte)gray;
                    _depthPixels[colorPixelIndex++] = (byte)gray;
                }

                ++colorPixelIndex;
            }
            // Copie a saída para bitmap

            _depthBitmap.WritePixels(
                    new Int32Rect(0, 0, frameDesc.Width, frameDesc.Height),
                    _depthPixels,
                    frameDesc.Width * _bytePerPixel,
                    0);
        }
    }
}
```

#####3. Visualizando Body
E por último, iremos visualizar os Copos que estão disponíveis, num máximo de 6.

Primeiro de tudo, vamos precisar de uma array para todos os "bodies" e um BodyFrameReader para processar os quadros.

```c#
// Todos os Objetos/Corpos rastreados
private Body[] _bodies = null;

//Leitor de frames para visualização na tela - Corpo
private BodyFrameReader _bodyReader = null;
```

Inicializar o nosso rastreamento de corpo é muito fácil - Alocar o tamanho correto para organismos com base em Bodycount, abrir um leitor e começar a rastrear novos quadros.

```c#
private void InitializeBody()
{
    if (_kinect == null) return;

    //Aloca o array pro "Body"
    _bodies = new Body[_kinect.BodyFrameSource.BodyCount];

    //Inicia o leitor
    _bodyReader = _kinect.BodyFrameSource.OpenReader();

    // Liga os eventos
    _bodyReader.FrameArrived += OnBodyFrameArrived;
}
```
Mais uma vez, seremos capazes de obter uma FrameReference dos argumentos de eventos que podemos usar para adquirir um BodyFrame. Com este quadro vamos atualizar nosso _bodies e desenhar os rastreados em um novo método chamado DrawBody.

```c#
private void OnBodyFrameArrived(object sender, BodyFrameArrivedEventArgs e)
{
    //Pega as referências aos frames
    BodyFrameReference bodyRefer = e.FrameReference;

    if (bodyRefer == null) return;

    //Pega os frames do "Body"
    BodyFrame bodyFrame = bodyRefer.AcquireFrame();

    if (bodyFrame == null) return;

    using (bodyFrame)
    {
        //Adquire as informações do "Body"
        bodyFrame.GetAndRefreshBodyData(_bodies);

        //Apaga os esqueletos do canvas
        BodyCanvas.Children.Clear();

        // loop de todos os "bodies"
        foreach (Body body in _bodies)
        {
            //Apenas processa os "body" rastreados                
            if (body.IsTracked)
            {
                DrawBody(body);
            }
        }

    }
}
```

Em nosso DrawBody-method vamos passar por todas as juntas do Body e desenhá-las usando outro método chamado "DrawJoint".

```c#
private void DrawBody(Body body)
{
    //Draw points //Desenha os pontos
    foreach (JointType type in body.Joints.Keys)
    {
        // Draw all the body joints
        switch (type)
        {
            case JointType.Head:
                DrawJoint(body.Joints[JointType.Head], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.Neck:
                DrawJoint(body.Joints[JointType.Neck], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.SpineShoulder:
                DrawJoint(body.Joints[JointType.SpineShoulder], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.ShoulderLeft:
                DrawJoint(body.Joints[JointType.ShoulderLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.ShoulderRight:
                DrawJoint(body.Joints[JointType.ShoulderRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.ElbowLeft:
                DrawJoint(body.Joints[JointType.ElbowLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.ElbowRight:                        
                DrawJoint(body.Joints[JointType.ElbowRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.WristLeft:                        
                DrawJoint(body.Joints[JointType.WristLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.WristRight:                        
                DrawJoint(body.Joints[JointType.WristRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.SpineMid:                      
                DrawJoint(body.Joints[JointType.SpineMid], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.SpineBase:                      
                DrawJoint(body.Joints[JointType.SpineBase], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.HipLeft:                    
                DrawJoint(body.Joints[JointType.HipLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.HipRight:                      
                DrawJoint(body.Joints[JointType.HipRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.KneeLeft:         
                DrawJoint(body.Joints[JointType.KneeLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.KneeRight:
                DrawJoint(body.Joints[JointType.KneeRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.AnkleLeft:
                DrawJoint(body.Joints[JointType.AnkleLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.AnkleRight:
                DrawJoint(body.Joints[JointType.AnkleRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.FootLeft:

                DrawJoint(body.Joints[JointType.FootLeft], 15, Brushes.Red, 2, Brushes.Red);
                break;
            case JointType.FootRight:

                DrawJoint(body.Joints[JointType.FootRight], 15, Brushes.Red, 2, Brushes.Red);
                break;
        }

    }
}
```

No primeiro, irá verificar se o Body é rastreado, caso contrário, vamos ignorá-lo. Em segundo lugar, vamos mapear a distância do CameraPoint para ColorSpace usando a CoordienateMapper para que a nova posição estará no local correto em nossa imagem. 
Por último, mas não menos importante, vamos criar um controle WPF Ellipse com base nos valores especificados e adicioná-lo à nossas BodyCanvas. Após algumas verificações extras vamos alinhá-lo à posição correta na tela.

```c#
private void DrawJoint(Joint joint, double radius, SolidColorBrush fill, double borderWidth, SolidColorBrush border)
{
    //Mapeia do "CameraPoint" para o "ColorSpace"
    ColorSpacePoint colorPoint = _kinect.CoordinateMapper.MapCameraPointToColorSpace(joint.Position);

    //Cria os elementos do Canvas baseado nos parâmetros
    Ellipse el = new Ellipse();
    el.Fill = fill;
    el.Stroke = border;
    el.StrokeThickness = borderWidth;
    el.Width = el.Height = radius;

    //Adiciona a "Ellipse" no canvas
    BodyCanvas.Children.Add(el);

    //Evita exceções com base no mal rastreamento
    if (float.IsInfinity(colorPoint.X) || float.IsInfinity(colorPoint.Y)) return;

    // Alinha a "Ellipse" no canvas
    Canvas.SetLeft(el, (colorPoint.X - el.Width) / 2);
    Canvas.SetTop(el, (colorPoint.Y - el.Height) / 2);

}
```

#####Conclusão

Aprendemos como podemos implementar três fluxos básicos - Color, Depth e Body, e vusializá-los para o usiário.
Note que cada tipo de saída são usados os mesmos princípios com poucos diferenças, devido as dados.

Você poderá visualizar o projeto completo em GitHub\mocap\Basics\KinectSample

Obrigado, Fellype Layunne

Fontes :
http://www.kinectingforwindows.com/2014/03/03/gen-ii-kinect-basics-overview/
