https://pdf.bban.top/10.1109/ijcnn60899.2024.10651486.pdf
Deep neural networks are widely used in tasks such
as autonomous driving and computer vision. Previous studies
have shown that it is susceptible to adversarial attacks, resulting
in erroneous outputs. However, adversarial attacks against object
detection networks are difficult to implement due to the high
complexity of the object detection algorithm itself. We propose
a transferable adversarial attack method for object detection
networks, and collect a large number of real car images for
model training and testing. We design a classification probability
loss function based on inter-class probability distribution and an
IoU loss function based on the predicted bounding box to train
the generation of adversarial perturbations. The perturbation is
covered on the hood of the car so that the vehicle can successfully
escape the object detection model. At the same time, we place
the printed adversarial patch on real-world cars and use methods
such as perspective transformation and affine transformation to
enhance the robustness of adversarial attacks in various complex
physical environments. The experimental results in indoor and
outdoor scenes show that the adversarial perturbation jointly
trained by the above two loss functions can successfully attack the
YOLOv3 detector, reducing the number of cars detected by the
detector by 91.2% and 90.7% respectively. The proposed attack
method performs well in both the digital and physical domains
and can be transferred between different detection models.

Ссылается на:
[1] I. J. Goodfellow, J. Shlens, and C. Szegedy, “Explaining and harnessing
adversarial examples,” arXiv preprint arXiv:1412.6572, 2014.[[EXPLAINING AND HARNESSING ADVERSARIAL EXAMPLES 2015]]
[2] A. Madry, A. Makelov, L. Schmidt, D. Tsipras, and A. Vladu, “Towards
deep learning models resistant to adversarial attacks,” arXiv preprint
arXiv:1706.06083, 2017.[[Towards Deep Learning Models Resistant to Adversarial Attacks 2017]]
[3] S.-M. Moosavi-Dezfooli, A. Fawzi, and P. Frossard, “Deepfool: a simple
and accurate method to fool deep neural networks,” in Proceedings of
the IEEE conference on computer vision and pattern recognition, 2016,
pp. 2574–2582.[[DeepFool a simple and accurate method to fool deep neural networks 2016]]
[5] C. Xie, J. Wang, Z. Zhang, Y. Zhou, L. Xie, and A. Yuille, “Adversarial
examples for semantic segmentation and object detection,” in Proceed-
ings of the IEEE international conference on computer vision, 2017, pp.
1369–1378.
[6] D. Song, K. Eykholt, I. Evtimov, E. Fernandes, B. Li, A. Rahmati,
F. Tramer, A. Prakash, and T. Kohno, “Physical adversarial examples for
object detectors,” in 12th USENIX workshop on offensive technologies
(WOOT 18), 2018.
[7] X. Liu, H. Yang, Z. Liu, L. Song, H. Li, and Y. Chen, “Dpatch:
An adversarial patch attack on object detectors,” arXiv preprint
arXiv:1806.02299, 2018.
[8] T. B. Brown, D. Man´e, A. Roy, M. Abadi, and J. Gilmer, “Adversarial
patch,” arXiv preprint arXiv:1712.09665, 2017.[[Adversarial Patch 2018]]
[9] A. Athalye, L. Engstrom, A. Ilyas, and K. Kwok, “Synthesizing robust
adversarial examples,” in International conference on machine learning.
PMLR, 2018, pp. 284–293.
[10] A. Kurakin, I. J. Goodfellow, and S. Bengio, “Adversarial examples
in the physical world,” in Artificial intelligence safety and security.
Chapman and Hall/CRC, 2018, pp. 99–112.
[11] M. Sharif, S. Bhagavatula, L. Bauer, and M. K. Reiter, “Accessorize to
a crime: Real and stealthy attacks on state-of-the-art face recognition,”
in Proceedings of the 2016 acm sigsac conference on computer and
communications security, 2016, pp. 1528–1540.
[12] K. Eykholt, I. Evtimov, E. Fernandes, B. Li, A. Rahmati, C. Xiao,
A. Prakash, T. Kohno, and D. Song, “Robust physical-world attacks
on deep learning visual classification,” in Proceedings of the IEEE
conference on computer vision and pattern recognition, 2018, pp. 1625–
1634.
[13] T. Wu, X. Ning, W. Li, R. Huang, H. Yang, and Y. Wang, “Physical
adversarial attack on vehicle detector in the carla simulator,” arXiv
preprint arXiv:2007.16118, 2020.
[14] J. Wang, A. Liu, Z. Yin, S. Liu, S. Tang, and X. Liu, “Dual attention
suppression attack: Generate adversarial camouflage in physical world,”
in Proceedings of the IEEE/CVF Conference on Computer Vision and
Pattern Recognition, 2021, pp. 8565–8574.
[15] Y. Zhang, H. Foroosh, P. David, and B. Gong, “Camou: Learning
physical vehicle camouflages to adversarially attack detectors in the
wild,” in International Conference on Learning Representations, 2018.
[16] J. Lu, H. Sibai, and E. Fabry, “Adversarial examples that fool detectors,”
arXiv preprint arXiv:1712.02494, 2017.
[17] X. Wei, S. Liang, N. Chen, and X. Cao, “Transferable adversarial attacks
for image and video object detection,” arXiv preprint arXiv:1811.12641,
2018.
[18] M. Lee and Z. Kolter, “On physical adversarial patches for object
detection,” arXiv preprint arXiv:1906.11897, 2019.
[19] D. Song, K. Eykholt, I. Evtimov, E. Fernandes, B. Li, A. Rahmati,
F. Tramer, A. Prakash, and T. Kohno, “Physical adversarial examples for
object detectors,” in 12th USENIX workshop on offensive technologies
(WOOT 18), 2018.
[22] S. Thys, W. Van Ranst, and T. Goedem´e, “Fooling automated surveil-
lance cameras: adversarial patches to attack person detection,” in Pro-
ceedings of the IEEE/CVF conference on computer vision and pattern
recognition workshops, 2019, pp. 0–0.
[23] Z. Wu, S.-N. Lim, L. S. Davis, and T. Goldstein, “Making an invisibility
cloak: Real world adversarial attacks on object detectors,” in Computer
Vision–ECCV 2020: 16th European Conference, Glasgow, UK, August
23–28, 2020, Proceedings, Part IV 16. Springer, 2020, pp. 1–17.
[24] S. Komkov and A. Petiushko, “Advhat: Real-world adversarial attack
on arcface face id system,” in 2020 25th International Conference on
Pattern Recognition (ICPR). IEEE, 2021, pp. 819–826.