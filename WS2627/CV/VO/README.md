# Computer Vision (VO)

## Exam dates

|  | Date, Time, Place |
|--------|----------------|
| 1st exam date  | 01/27/27, 8:45am (HS Lise Meitner) |
| 2nd exam date  | tba |
| 3d exam date   | tba |

## News / Important dates

- **Begin of lecture**: Oct. 7, 2026 (Vorbesprechung/Administrative stuff)
- **Location**: Seminarraum 1 (CPM Building, 1st floor)
- **Time**: 8:30am (first lecture starts at 9:00am on Oct. 7, 2026)

## General

*Many of the lectures are available as pre-recorded videos from previous (COVID) years. You can watch them anytime, but note that part of the material might not exactly match the material presented in the 2025/2026 lecture and that there will be additional content this year.*

## Slack

We have a Slack channel `#computervision` on [slack.com](https://visel.slack.com). You can sign up with your `@sbg.ac.at`, `@plus.ac.at`, `@cosy.sbg.ac.at` or your `@stud.sbg.ac.at` email address. This is quite useful as you can always ask questions, or we can schedule additional online/in-person meetings where I can answer any questions you might have.

## Grading

Grading is based on a written **final exam** at the end of the semester or within the semester break. However, I am quite flexible regarding exam dates, and we will find dates that work for everyone. There will be **three** dates for this exam (announced above).

### On the use of AI tools

The use of AI tools is **not permitted** during the exam, see § 2a [HS-QSG](https://www.jusline.at/gesetz/hs-qsg/paragraf/2a).

## Material

One of the **literature resources** I do recommend for this course is the [Deep Learning Book](http://www.deeplearningbook.org/) by Goodfellow, Bengio and Courville (available online) which covers most of the deep learning basics (and more advanced topics as well).

Almost all of my course material is available through **Jupyter notebooks**. Those notebooks can be downloaded from the course's Github repository and also contain links to other resources. To check out the complete teaching repository (including the material for this semester), use:

```bash
git clone https://github.com/rkwitt/teaching.git
cd teaching/WS2627/CV
```

All notebooks can be found within the `material` subdirectory. Just go to the (topic) directory you want, start a Jupyter notebook server and run the notebook via, e.g.:

```bash
cd teaching/WS2627/CV
cd material/01.1_TensorBasics
jupyter notebook
```

*Please see the HowTo in the PS description on how to setup your system to run 
the notebooks.*

## Prerequisites

I do recommend refreshing your **linear algebra**, **statistics** and **analysis** knowledge before starting the course. Also, please make yourself familiar with Python as I do use Python almost exclusively (via Jupyter notebooks). Besides, you can start reading up on [PyTorch](https://pytorch.org/) which we will use as our environment for implementing deep learning approaches to computer vision.

## Course topics

Below is a more detailed list of topics covered in the course, subject to change depending on the progress we make. For many of the topics, I will also provide links to the relevant papers (primarily in the `papers` sub-directory within each topic-folder).

**Note**: In case you want to watch the videos, please *download* them first. Online viewing is possible (depending on your browser, but quality might be bad, at least this was the feedback I got from previous instances of this course).

- [**Introduction & Computer vision problems**](../material/IntroSlides.pdf)
- [Perceptron](../material/02_Perceptron/Perceptron.ipynb)
- [Automatic differentiation](../material/03_AutomaticDifferentiation/AutoGrad.ipynb)
- [Gradient-based optimization](../material/04_GradientBasedOptimization/GradientBasedOptimization.ipynb)
- Stochastic Gradient Descent and variants
- Multi-layer preceptron (MLP)
- Cross-entropy
- Convolution & Convolutional neural networks (CNNs)
- Residual learning
- Finetuning
- Autoencoders
- Attention & (Vision) transformers

### Prelimiaries

- [**Tensor basics**](../material/01.1_TensorBasics)

## Data

- [Ants/Bees data](https://drive.google.com/open?id=1izFo-gdrxvDy1klIlu-_RZn3JNTaeogg)

## Other useful resources

- [Anaconda](https://www.anaconda.com/download/)
- [scikit-learn](http://scikit-learn.org/stable/)
- [scikit-image](http://scikit-image.org/)
- [PyTorch](http://pytorch.org/)
- [Jax](https://jax.readthedocs.io/en/latest/index.html)
- [Convolution arithmetic](https://github.com/vdumoulin/conv_arithmetic)
- [Einops](https://einops.rocks/)
- [Einsum tutorial](https://rockt.github.io/2018/04/30/einsum)
