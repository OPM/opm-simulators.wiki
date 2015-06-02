Flat profile:

Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total           
 time   seconds   seconds    calls   s/call   s/call  name    
 13.42     38.92    38.92   151040     0.00     0.00  void Opm::fastSparseProduct(Eigen::SparseMatrix const&, Eigen::SparseMatrix const&, Eigen::SparseMatrix&)
  7.47     60.60    21.68    36356     0.00     0.00  void bilu_backsolve(BCRSMatrix const&, BlockVector&, BlockVector const&)
  6.13     78.38    17.78     1200     0.01     0.01  void bilu0_decomposition(BCRSMatrix&)
  4.56     91.61    13.23    50100     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::CwiseBinaryOp const&)
  4.50    104.66    13.05    81090     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::CwiseBinaryOp const&)
  4.14    116.67    12.01    36597     0.00     0.00  MatrixAdapter::applyscaleadd(double, BlockVector const&, BlockVector&) const
  3.75    127.54    10.87    33723     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::SparseDiagonalProduct const&)
  2.93    136.05     8.51      240     0.04     0.46  Opm::NewtonIterationBlackoilCPR::computeNewtonIncrement(Opm::LinearisedBlackoilResidual const&) const
  2.68    143.83     7.78     4251     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  2.49    151.04     7.21     6926     0.00     0.00  MatrixAdapter::apply(BlockVector const&, BlockVector&) const
  2.28    157.65     6.61    19758     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::CwiseBinaryOp const&)
  2.15    163.89     6.24 1729388164     0.00     0.00  Eigen::internal::sparse_cwise_binary_op_inner_iterator_selector::operator++()
  2.01    169.71     5.82     1815     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  1.88    175.17     5.46     2676     0.00     0.00  void Eigen::internal::set_from_triplets(__gnu_cxx::__normal_iterator const&, __gnu_cxx::__normal_iterator const&, Eigen::SparseMatrix&, int)
  1.83    180.47     5.30    19428     0.00     0.00  Eigen::Array::Array(Eigen::EigenBase const&)
  1.43    184.61     4.15 1003517953     0.00     0.00  Eigen::SparseMatrix::insertUncompressed(int, int)
  1.42    188.72     4.11 2587584269     0.00     0.00  Eigen::SparseMatrix::InnerIterator::InnerIterator(Eigen::SparseMatrix const&, int)
  1.21    192.24     3.52     1041     0.00     0.00  Opm::CPRPreconditioner::apply(BlockVector&, BlockVector const&)
  1.17    195.64     3.40     6885     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::CwiseUnaryOp const&)
  1.14    198.94     3.30      240     0.01     0.02  Opm::vertcatCollapseJacs(std::vector const&)
  1.12    202.20     3.26  4468213     0.00     0.00  void Amg::Aggregator::growAggregate(unsigned long const&, Amg::AggregatesMap const&, Amg::CoarsenCriterion const&)
  1.08    205.32     3.12    95127     0.00     0.00  Eigen::Array::Array(Eigen::Array const&)
  0.94    208.05     2.73                             Opm::PvtLiveOil::b(int, int const*, double const*, double const*, double const*, Opm::PhasePresence const*, double*, double*, double*) const
  0.93    210.74     2.69 126789001     0.00     0.00  Opm::linearInterpolation(std::vector const&, std::vector const&, double)
  0.92    213.41     2.67     9371     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::SparseDiagonalProduct const&)
  0.89    215.98     2.57    19370     0.00     0.00  Opm::spdiag(Eigen::Array const&)
  0.87    218.50     2.52    13272     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.86    221.00     2.51 2162116646     0.00     0.00  Eigen::internal::sparse_cwise_binary_op_inner_iterator_selector::operator++()
  0.86    223.49     2.49      720     0.00     0.01  void Amg::buildDependency(Amg::PropertiesGraph&, Amg::CoarsenCriterion::Matrix const&, Amg::CoarsenCriterion, bool)
  0.85    225.96     2.47                             Opm::PvtLiveOil::mu(int, int const*, double const*, double const*, double const*, Opm::PhasePresence const*, double*, double*, double*) const
  0.79    228.25     2.30 370770198     0.00     0.00  void std::__insertion_sort(int*, int*)
  0.77    230.47     2.22     2676     0.00     0.00  Eigen::SparseMatrix::sumupDuplicates()
  0.71    232.53     2.06                             Opm::PvtLiveGas::rvSat(int, int const*, double const*, double*, double*) const
  0.70    234.57     2.04                             Opm::PvtLiveOil::rsSat(int, int const*, double const*, double*, double*) const
  0.70    236.60     2.03 379240136     0.00     0.00  compressed_base_array_unmanaged::operator[](unsigned long) const
  0.68    238.56     1.96 35144921     0.00     0.00  Opm::SatFuncGwseg::evalPcDeriv(double const*, double*, double*, Opm::EPSTransforms const*) const
  0.67    240.52     1.96    22779     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.67    242.47     1.95    46862     0.00     0.00  Eigen::Matrix::Matrix(Eigen::MatrixBase const&)
  0.64    244.34     1.87                             Opm::PvtLiveGas::mu(int, int const*, double const*, double const*, double const*, Opm::PhasePresence const*, double*, double*, double*) const
  0.63    246.17     1.83                             Opm::PvtLiveGas::b(int, int const*, double const*, double const*, double const*, Opm::PhasePresence const*, double*, double*, double*) const
  0.54    247.73     1.56      720     0.00     0.00  BCRSMatrix::BCRSMatrix(BCRSMatrix const&)
  0.53    249.27     1.54     1575     0.00     0.01  Opm::UpwindSelector::UpwindSelector(UnstructuredGrid const&, Opm::HelperOps const&, Eigen::Array const&)
  0.49    250.68     1.41 1399783488     0.00     0.00  Eigen::internal::sparse_cwise_binary_op_inner_iterator_selector::operator++()
  0.46    252.02     1.34    33208     0.00     0.00  Opm::AutoDiffBlock::AutoDiffBlock(Eigen::Array&&, std::vector&&)
  0.44    253.29     1.27   421938     0.00     0.00  void Opm::(anonymous namespace)::initFacePressure(int, int, Opm::UgGridHelpers::FaceCellsProxy, double*, double*, Opm::BlackoilState&)
  0.40    254.45     1.16    23342     0.00     0.00  BlockVector::operator=(BlockVector const&)
  0.39    255.59     1.14  4460997     0.00     0.00  unsigned long Amg::AggregatesMap::breadthFirstSearch(unsigned long const&, unsigned long const&, Amg::MatrixGraph const&, SLList&, Amg::AggregatesMap::DummyEdgeVisitor&, Amg::BaseConnectivityConstructor::ConnectedBuilder&, IteratorPropertyMap&) const
  0.33    256.55     0.96 13995765     0.00     0.00  Opm::SatFuncGwseg::evalKrDeriv(double const*, double*, double*, Opm::EPSTransforms const*, Opm::EPSTransforms const*, Opm::SatHyst const*) const
  0.30    257.41     0.87 32682046     0.00     0.00  int Amg::visitNeighbours(Amg::PropertiesGraph const&, Amg::PropertiesGraph::VertexDescriptor const&, Amg::Aggregator::AggregateVisitor&)
  0.29    258.25     0.84 12448795     0.00     0.00  Amg::Aggregator::connectivity(unsigned long const&, Amg::AggregatesMap const&) const
  0.28    259.07     0.82     1281     0.00     0.04  BiCGSTABSolver::apply(BlockVector&, BlockVector&, InverseOperatorResult&)
  0.28    259.88     0.81    13852     0.00     0.00  SeqScalarProduct::dot(BlockVector const&, BlockVector const&)
  0.27    260.68     0.80 114902333     0.00     0.00  compressed_base_array_unmanaged::operator[](unsigned long)
  0.25    261.39     0.72    18641     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.25    262.11     0.72 110449496     0.00     0.00  std::pair std::_Rb_tree::_M_insert_unique(unsigned long const&)
  0.24    262.80     0.69     8069     0.00     0.00  Opm::AutoDiffBlock::operator-(Opm::AutoDiffBlock const&) const
  0.24    263.49     0.69      480     0.00     0.00  Opm::DuneMatrix::DuneMatrix(Eigen::SparseMatrix const&)
  0.24    264.18     0.69    17658     0.00     0.00  Amg::Transfer::restrictVector(Amg::AggregatesMap const&, BlockVector&, BlockVector const&, Amg::SequentialInformation const&)
  0.23    264.86     0.68   630788     0.00     0.00  Eigen::SparseMatrix::nonZeros() const
  0.23    265.54     0.68     1794     0.00     0.01  Opm::BlackoilPropsAdFromDeck::applyVap(Opm::AutoDiffBlock&, Opm::AutoDiffBlock const&, std::vector const&, double) const
  0.22    266.18     0.64     5262     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::SparseDiagonalProduct const&)
  0.22    266.81     0.63 27991530     0.00     0.00  Opm::linearInterpolationDerivative(std::vector const&, std::vector const&, double)
  0.22    267.43     0.63 370770198     0.00     0.00  void std::__introsort_loop(int*, int*, long)
  0.20    268.02     0.59 72775505     0.00     0.00  std::pair std::_Rb_tree::_M_insert_unique(unsigned long const&)
  0.20    268.60     0.58     5886     0.00     0.01  Amg::AMG::mgc(Amg::AMG::LevelContext&)
  0.20    269.18     0.58      945     0.00     0.00  Opm::BlackoilModelBase::applyThresholdPressures(Opm::AutoDiffBlock&)
  0.19    269.73     0.55 10139756     0.00     0.00  Amg::Aggregate::add(std::vector&)
  0.19    270.27     0.54    17658     0.00     0.00  void Amg::Transfer::prolongateVector(Amg::AggregatesMap const&, BlockVector&, BlockVector&, double, Amg::SequentialInformation const&)
  0.18    270.78     0.51     8207     0.00     0.00  SeqScalarProduct::norm(BlockVector const&)
  0.18    271.29     0.51      720     0.00     0.02  std::tuple Amg::Aggregator::build(BCRSMatrix const&, Amg::PropertiesGraph&, Amg::AggregatesMap&, Amg::CoarsenCriterion const&, bool)
  0.17    271.77     0.48      720     0.00     0.00  void Amg::BaseGalerkinProduct::calculate(BCRSMatrix const&, Amg::AggregatesMap const&, BCRSMatrix&, Amg::SequentialInformation const&, NegateSet const&)
  0.16    272.23     0.47    31543     0.00     0.00  void std::__uninitialized_default_n_1::__uninit_default_n(Eigen::SparseMatrix*, unsigned long)
  0.15    272.67     0.44    36356     0.00     0.00  SeqILU0::apply(BlockVector&, BlockVector const&)
  0.15    273.11     0.44 350536700     0.00     0.00  Eigen::internal::sparse_cwise_binary_op_inner_iterator_selector::operator++()
  0.15    273.54     0.44 28884884     0.00     0.00  int Amg::visitNeighbours(Amg::PropertiesGraph const&, Amg::PropertiesGraph::VertexDescriptor const&, Amg::Aggregator::AggregateVisitor&)
  0.14    273.96     0.42      240     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::Block const&)
  0.14    274.36     0.40     5005     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  0.12    274.71     0.35     9528     0.00     0.00  BlockVector::BlockVector(BlockVector const&)
  0.12    275.06     0.35     1604     0.00     0.00  Opm::AutoDiffGrid::faceCellsToEigen(UnstructuredGrid const&)
  0.12    275.41     0.35      716     0.00     0.00  Eigen::Matrix::Matrix(Eigen::MatrixBase const&)
  0.12    275.75     0.34    18698     0.00     0.00  block_vector_unmanaged::operator+=(block_vector_unmanaged const&)
  0.11    276.06     0.31                             Opm::SatFuncBase::initializeTableType(Opm::NonuniformTableLinear&, std::vector const&, std::vector const&, int)
  0.11    276.37     0.31     2282     0.00     0.00  void Eigen::SparseMatrix::reserveInnerVectors(Eigen::CwiseNullaryOp const&)
  0.10    276.67     0.30     1604     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::CwiseUnaryOp const&)
  0.10    276.97     0.30 10979842     0.00     0.00  int Amg::visitNeighbours(Amg::PropertiesGraph const&, Amg::PropertiesGraph::VertexDescriptor const&, Amg::Aggregator::FrontNeighbourCounter&)
  0.10    277.27     0.30     1030     0.00     0.00  Opm::PvtConstCompr::b(int, int const*, double const*, double const*, double const*, double*, double*, double*) const
  0.10    277.55     0.28     5829     0.00     0.00  Opm::BlackoilPropsAdFromDeck::mapPvtRegions(std::vector const&) const
  0.10    277.83     0.28      238     0.00     0.06  Opm::BlackoilModelBase::updateState(Eigen::Array const&, Opm::BlackoilState&, Opm::WellStateFullyImplicitBlackoil&)
  0.09    278.10     0.27     1652     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::SparseMatrix const&)
  0.09    278.36     0.26                             std::_Rb_tree_node::_Rb_tree_node(std::pair const&)
  0.09    278.61     0.26     4655     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.09    278.86     0.25     4998     0.00     0.00  void std::vector::emplace_back(Opm::AutoDiffBlock&&)
  0.07    279.06     0.20  4469307     0.00     0.00  Amg::Aggregate::add(unsigned long const&)
  0.07    279.26     0.20      945     0.00     0.04  Opm::BlackoilModelBase::computeMassFlux(int, Eigen::Array const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::DefaultBlackoilSolutionState const&)
  0.07    279.46     0.20      315     0.00     0.00  Opm::BlackoilModelBase::getConvergence(double, int)
  0.07    279.66     0.20                             bool boost::detail::lcast_ret_float(double&, char const*, char const*)
  0.07    279.86     0.20      945     0.00     0.01  Opm::BlackoilModelBase::fluidDensity(int, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.07    280.06     0.20     5824     0.00     0.00  Opm::AutoDiffBlock::operator+=(Opm::AutoDiffBlock const&)
  0.07    280.25     0.20                             std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.07    280.44     0.19     7678     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.07    280.63     0.19                             Opm::EPSTransforms::Transform::scaleSatDeriv(double, double, double, double) const
  0.06    280.81     0.18                             Opm::RawRecord::splitSingleRecordString()
  0.06    280.98     0.17     3780     0.00     0.00  Opm::AutoDiffBlock::operator/(Opm::AutoDiffBlock const&) const
  0.06    281.15     0.17      476     0.00     0.01  void Opm::collapseJacs(Opm::AutoDiffBlock const&, Eigen::SparseMatrix&)
  0.06    281.32     0.17                             bool __gnu_cxx::operator!=(__gnu_cxx::__normal_iterator const&, __gnu_cxx::__normal_iterator const&)
  0.06    281.48     0.16      791     0.00     0.01  Opm::BlackoilPropsAdFromDeck::capPress(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.05    281.64     0.16                             Opm::EPSTransforms::Transform::scaleSatDerivPc(double, double, double) const
  0.05    281.79     0.15      945     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.05    281.93     0.15      720     0.00     0.00  Opm::AutoDiffBlock Opm::operator*(Opm::AutoDiffBlock const&, double const&)
  0.05    282.07     0.14                             std::pair const& std::forward(std::remove_reference::type&)
  0.05    282.21     0.14 10139756     0.00     0.00  std::back_insert_iterator std::set_difference(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, std::back_insert_iterator)
  0.05    282.34     0.14     2676     0.00     0.00  std::vector::reserve(unsigned long)
  0.05    282.48     0.14      952     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.04    282.61     0.13                             std::_Rb_tree::_M_copy(std::_Rb_tree_node const*, std::_Rb_tree_node*)
  0.04    282.74     0.13     4078     0.00     0.00  Opm::AutoDiffBlock::operator+(Opm::AutoDiffBlock const&) const
  0.04    282.86     0.13      945     0.00     0.00  Opm::BlackoilModelBase::transMult(Opm::AutoDiffBlock const&) const
  0.04    282.98     0.12      480     0.00     0.01  Opm::(anonymous namespace)::eliminateVariable(std::vector const&, int)
  0.04    283.10     0.12  8939754     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.04    283.21     0.11     2520     0.00     0.00  Opm::AutoDiffBlock::operator-=(Opm::AutoDiffBlock const&)
  0.04    283.32     0.11      720     0.00     0.00  Amg::MatrixGraph::MutableMatrix* Amg::GalerkinProduct::build(Amg::MatrixGraph&, IteratorPropertyMap&, Amg::SequentialInformation const&, Amg::AggregatesMap const&, Amg::MatrixGraph::Matrix::size_type const&, NegateSet const&)
  0.04    283.43     0.11      315     0.00     0.00  Opm::BlackoilModelBase::updatePhaseCondFromPrimalVariable()
  0.04    283.54     0.11                             compute_cell_geometry_3d
  0.04    283.64     0.11 26913237     0.00     0.00  std::vector::reserve(unsigned long) [clone .constprop.1704]
  0.03    283.74     0.10 14562904     0.00     0.00  void std::__insertion_sort(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator)
  0.03    283.84     0.10 10423438     0.00     0.00  std::_Rb_tree_iterator std::_Rb_tree::_M_insert_unique_(std::_Rb_tree_const_iterator, unsigned long const&)
  0.03    283.94     0.10  4460997     0.00     0.00  BCRSMatrix::CreateIterator::operator++()
  0.03    284.04     0.10      315     0.00     0.04  Opm::BlackoilPropsAdFromDeck::relperm(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.03    284.14     0.10      240     0.00     0.13  void Amg::AMG::createHierarchies(Amg::CoarsenCriterion const&, MatrixAdapter&, Amg::SequentialInformation const&)
  0.03    284.24     0.10                             Opm::EPSTransforms::Transform::scaleSatPc(double, double, double) const
  0.03    284.34     0.10                             Opm::EPSTransforms::Transform::scaleSat(double, double, double, double) const
  0.03    284.44     0.10                             std::iterator_traits::difference_type std::count(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, char const&)
  0.03    284.54     0.10  4461717     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.03    284.64     0.10                             Opm::WellsManager::setupCompressedToCartesian(int const*, int, std::map&)
  0.03    284.74     0.10                             std::_Rb_tree::_M_destroy_node(std::_Rb_tree_node*)
  0.03    284.84     0.10      720     0.00     0.00  BCRSMatrix::operator=(double const&)
  0.03    284.93     0.10 74644080     0.00     0.00  void std::vector::emplace_back(int&&, int&&, double&)
  0.03    285.02     0.09                             __gnu_cxx::new_allocator::allocate(unsigned long, void const*)
  0.03    285.11     0.09                             Opm::RockCompressibility::transMult(double) const
  0.03    285.19     0.08     4186     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.03    285.27     0.08      315     0.00     0.23  Opm::BlackoilModelBase::assembleMassBalanceEq(Opm::DefaultBlackoilSolutionState const&)
  0.03    285.35     0.08       29     0.00     0.02  Opm::HelperOps::HelperOps(UnstructuredGrid const&)
  0.03    285.43     0.08                             __gnu_cxx::new_allocator::new_allocator(__gnu_cxx::new_allocator const&)
  0.02    285.50     0.07      714     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.02    285.57     0.07                             decltype (_S_construct({parm#1}, {parm#2}, (forward)({parm#3}))) std::allocator_traits::construct(std::allocator&, std::_Rb_tree_node*, std::pair const&)
  0.02    285.64     0.07      720     0.00     0.00  Amg::PropertiesGraph::PropertiesGraph(Amg::MatrixGraph&, IdentityMap const&, IdentityMap const&)
  0.02    285.71     0.07                             std::_Rb_tree::_M_put_node(std::_Rb_tree_node*)
  0.02    285.78     0.07                             std::_Rb_tree::_M_clone_node(std::_Rb_tree_node const*)
  0.02    285.85     0.07                             std::_Rb_tree::_S_left(std::_Rb_tree_node_base*)
  0.02    285.91     0.07      315     0.00     0.00  Opm::BlackoilModelBase::variableStateInitials(Opm::BlackoilState const&, Opm::WellStateFullyImplicitBlackoil const&) const
  0.02    285.98     0.07                             void std::__adjust_heap(int*, long, long, int)
  0.02    286.04     0.06 10139756     0.00     0.00  std::vector::operator=(std::vector const&)
  0.02    286.10     0.06  2586403     0.00     0.00  std::_Sp_counted_base::_M_release()
  0.02    286.16     0.06     9256     0.00     0.00  Eigen::internal::assign_impl::run(Eigen::Map&, Eigen::CwiseNullaryOp const&)
  0.02    286.22     0.06      315     0.00     0.00  Opm::BlackoilModelBase::convergenceReduction(Eigen::Array const&, Eigen::Array const&, Eigen::Array const&, std::array&, std::array&, std::array&, std::vector&, int, int) const
  0.02    286.28     0.06                             Opm::PIDTimeStepControl::computeTimeStepSize(double, int, Opm::SimulatorState const&) const
  0.02    286.34     0.06      315     0.00     0.00  Opm::AutoDiffBlock::variables(std::vector const&)
  0.02    286.39     0.06 14891790     0.00     0.00  Amg::PropertiesGraph::beginEdges(unsigned long const&)
  0.02    286.45     0.06                             Opm::RockCompressibility::poroMultDeriv(double) const
  0.02    286.50     0.05 14562904     0.00     0.00  void std::__introsort_loop(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, long)
  0.02    286.55     0.05 13217492     0.00     0.00  void std::vector::emplace_back(unsigned long&&)
  0.02    286.60     0.05     3780     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.02    286.65     0.05      952     0.00     0.00  Opm::sign(Eigen::Array const&)
  0.02    286.70     0.05      714     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.02    286.75     0.05      240     0.00     0.07  void Amg::MatrixHierarchy::build(Amg::CoarsenCriterion const&)
  0.02    286.80     0.05                             std::_Rb_tree::_M_get_node()
  0.02    286.85     0.05                             std::_Rb_tree::_M_get_Node_allocator()
  0.02    286.90     0.05                             compute_face_geometry_3d
  0.01    286.94     0.04 11448831     0.00     0.00  std::vector::push_back(unsigned long const&)
  0.01    286.98     0.04      897     0.00     0.00  Opm::BlackoilPropsAdFromDeck::rvSat(Opm::AutoDiffBlock const&, std::vector const&) const
  0.01    287.02     0.04      714     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.01    287.06     0.04                             boost::filesystem::path::path(boost::filesystem::directory_entry const&, boost::enable_if::type*)
  0.01    287.10     0.04                             _ZN9__gnu_cxx13new_allocatorISt13_Rb_tree_nodeISt4pairIKS2_IiiEPKN3Opm14MULTREGTRecordEEEE9constructISA_IRKS9_EEEvPT_DpOT0_
  0.01    287.14     0.04                             __gnu_cxx::__normal_iterator::base() const
  0.01    287.18     0.04                             _ZNSt16allocator_traitsISaISt13_Rb_tree_nodeISt4pairIKS1_IiiEPKN3Opm14MULTREGTRecordEEEEE12_S_constructIS9_IRKS8_EEENSt9enable_ifIXsrNSB_18__construct_helperIT_IDpT0_EEE5valueEvE4typeERSA_PSH_DpOSI_
  0.01    287.22     0.04                             std::_Rb_tree::_S_left(std::_Rb_tree_node_base const*)
  0.01    287.25     0.04  4460997     0.00     0.00  void Amg::BaseConnectivityConstructor::constructNonOverlapConnectivity(Amg::SparsityBuilder&, Amg::MatrixGraph&, IteratorPropertyMap&, Amg::AggregatesMap const&, Amg::MatrixGraph::VertexDescriptor const&)
  0.01    287.29     0.04                             Opm::EPSTransforms::Transform::scaleKr(double, double, double) const
  0.01    287.32     0.04                             __gnu_cxx::new_allocator::max_size() const
  0.01    287.36     0.04                             std::_Rb_tree_node* std::_Rb_tree::_M_create_node(std::pair const&)
  0.01    287.39     0.03  4469157     0.00     0.00  Amg::Aggregate::seed(unsigned long const&)
  0.01    287.42     0.03  1070705     0.00     0.00  Eigen::internal::CompressedStorage::reallocate(unsigned long)
  0.01    287.45     0.03   286101     0.00     0.00  Opm::SaturationPropsFromDeck::capPress(int, double const*, int const*, double*, double*) const
  0.01    287.48     0.03     1190     0.00     0.00  Eigen::Array Opm::subset(Eigen::Array const&, Opm::Span const&)
  0.01    287.51     0.03      945     0.00     0.00  Eigen::internal::redux_impl::run(Eigen::CwiseUnaryOp const&, Eigen::internal::scalar_max_op const&)
  0.01    287.54     0.03      897     0.00     0.00  Opm::BlackoilPropsAdFromDeck::rsSat(Opm::AutoDiffBlock const&, std::vector const&) const
  0.01    287.57     0.03      315     0.00     0.00  Opm::PvtConstCompr::mu(int, int const*, double const*, double const*, double const*, double*, double*, double*) const
  0.01    287.60     0.03                             Opm::isStarToken(std::string const&, std::string&, std::string&)
  0.01    287.63     0.03                             Opm::RawRecord::charIsSeparator(char)
  0.01    287.66     0.03                             Opm::RawRecord::processSeparatorCharacter(std::string&, char const&, char&)
  0.01    287.69     0.03                             Opm::RawRecord::processNonSpecialCharacters(std::string&, char const&)
  0.01    287.72     0.03                             __gnu_cxx::new_allocator::deallocate(std::_Rb_tree_node*, unsigned long)
  0.01    287.75     0.03                             void __gnu_cxx::new_allocator::destroy(std::_Rb_tree_node*)
  0.01    287.78     0.03                             __gnu_cxx::new_allocator::new_allocator()
  0.01    287.81     0.03                             Opm::GridProperty::checkLimits(int, int) const
  0.01    287.84     0.03                             Opm::EPSTransforms::Transform::scaleKrDeriv(double, double) const
  0.01    287.87     0.03                             Opm::BlackoilPropertiesFromDeck::matrix(int, double const*, double const*, double const*, int const*, double*, double*) const
  0.01    287.90     0.03                             __gnu_cxx::__normal_iterator::operator*() const
  0.01    287.93     0.03                             std::__shared_ptr::operator->() const
  0.01    287.96     0.03                             std::vector::end() const
  0.01    287.99     0.03                             std::vector::begin() const
  0.01    288.02     0.03                             std::vector::size() const
  0.01    288.05     0.03                             std::shared_ptr::shared_ptr(std::shared_ptr const&)
  0.01    288.08     0.03                             std::__shared_count::__shared_count(std::__shared_count const&)
  0.01    288.11     0.03                             std::_Rb_tree::_S_right(std::_Rb_tree_node_base const*)
  0.01    288.14     0.03                             std::_Rb_tree::_S_right(std::_Rb_tree_node_base*)
  0.01    288.16     0.02 10139756     0.00     0.00  void std::sort(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator)
  0.01    288.18     0.02  9690531     0.00     0.00  std::vector::resize(unsigned long)
  0.01    288.20     0.02  2375153     0.00     0.00  std::_Sp_counted_base::_M_add_ref_copy()
  0.01    288.22     0.02   712532     0.00     0.00  Opm::BlackoilPropsAdFromDeck::updateSatOilMax(std::vector const&)
  0.01    288.24     0.02   227934     0.00     0.00  std::vector::~vector()
  0.01    288.26     0.02    21358     0.00     0.00  Opm::AutoDiffBlock::operator*(Opm::AutoDiffBlock const&) const
  0.01    288.28     0.02    12149     0.00     0.00  std::vector::vector(std::vector const&)
  0.01    288.30     0.02    10923     0.00     0.00  void Eigen::SparseMatrix::reserveInnerVectors(Eigen::CwiseNullaryOp const&)
  0.01    288.32     0.02     1920     0.00     0.00  BCRSMatrix::allocate(unsigned long, unsigned long, unsigned long, bool, bool)
  0.01    288.34     0.02      630     0.00     0.00  Eigen::Array* std::__uninitialized_copy::__uninit_copy(Eigen::Array*, Eigen::Array*, Eigen::Array*)
  0.01    288.36     0.02       30     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.01    288.38     0.02       29     0.00     0.00  Opm::AutoDiffGrid::extractInternalFaces(UnstructuredGrid const&, Eigen::Array&, Eigen::Array&)
  0.01    288.40     0.02        1     0.02     0.02  void Opm::DerivedGeology::tpfa_loc_trans_compute_(UnstructuredGrid const&, double const*, Eigen::Array&)
  0.01    288.42     0.02                             std::shared_ptr Opm::ParserItemScan(Opm::ParserIntItem const*, std::shared_ptr)
  0.01    288.44     0.02                             Opm::EclipseWriterDetails::restrictAndReorderToActiveCells(std::vector&, int, int const*)
  0.01    288.46     0.02                             Opm::Box::initIndexList()
  0.01    288.48     0.02                             bool boost::detail::parse_inf_nan_impl(char const*, char const*, double&, char const*, char const*, char const*, char const*, char, char)
  0.01    288.50     0.02                             bool boost::detail::lc_iequal(char const*, char const*, char const*, unsigned int)
  0.01    288.52     0.02                             __gnu_cxx::__normal_iterator::operator++()
  0.01    288.54     0.02                             Opm::EclipseGrid::hasCellInfo() const
  0.01    288.56     0.02                             Opm::EPSTransforms::Transform::scaleSatInv(double, double, double, double) const
  0.01    288.58     0.02                             Opm::RockCompressibility::transMultDeriv(double) const
  0.01    288.60     0.02                             Opm::RockCompressibility::poroMult(double) const
  0.01    288.62     0.02                             std::vector::size() const
  0.01    288.64     0.02                             std::_Rb_tree::_M_root() const
  0.01    288.66     0.02                             std::_Tuple_impl::_Tuple_impl(double&)
  0.01    288.68     0.02                             std::_Bit_reference::_Bit_reference(unsigned long*, unsigned long)
  0.01    288.70     0.02                             std::_Bit_iterator_base::_Bit_iterator_base(unsigned long*, unsigned int)
  0.01    288.72     0.02                             std::map::at(std::string const&)
  0.01    288.74     0.02                             std::__add_r_ref::type std::get(std::tuple&&)
  0.01    288.76     0.02                             std::operator-(std::_Bit_iterator_base const&, std::_Bit_iterator_base const&)
  0.01    288.78     0.02                             findconnections
  0.01    288.79     0.02      944     0.00     0.00  SLList::clear()
  0.01    288.81     0.02                             std::allocator::~allocator()
  0.01    288.82     0.02                             void std::vector::_M_emplace_back_aux(int&&, int&&, double&)
  0.01    288.84     0.02                             void std::__insertion_sort(unsigned long*, unsigned long*)
  0.00    288.85     0.01   409430     0.00     0.00  Opm::Equil::isConstPc(Opm::BlackoilPropertiesInterface const&, int, int)
  0.00    288.86     0.01   209445     0.00     0.00  Eigen::SparseMatrix::swap(Eigen::SparseMatrix&)
  0.00    288.87     0.01   181654     0.00     0.00  Opm::SaturationPropsFromDeck::satRange(int, int const*, double*, double*) const
  0.00    288.88     0.01    69330     0.00     0.00  Eigen::SparseMatrix::setZero()
  0.00    288.89     0.01    67755     0.00     0.00  std::vector::vector(unsigned long, bool const&, std::allocator const&)
  0.00    288.90     0.01    16826     0.00     0.00  Opm::detail::infinityNormWell(Opm::AutoDiffBlock const&, boost::any const&)
  0.00    288.91     0.01     6885     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  0.00    288.92     0.01     5886     0.00     0.01  Amg::AMG::apply(BlockVector&, BlockVector const&)
  0.00    288.93     0.01     4932     0.00     0.00  Opm::AutoDiffBlock::null()
  0.00    288.94     0.01     1041     0.00     0.00  Amg::AMG::pre(BlockVector&, BlockVector&)
  0.00    288.95     0.01     1030     0.00     0.00  Opm::BlackoilPropsAdFromDeck::bWat(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.00    288.96     0.01      720     0.00     0.00  Amg::MatrixGraph::MatrixGraph(BCRSMatrix const&)
  0.00    288.97     0.01      392     0.00     0.02  Opm::BlackoilModelBase::computeAccum(Opm::DefaultBlackoilSolutionState const&, int)
  0.00    288.98     0.01      392     0.00     0.00  Opm::BlackoilModelBase::poroMult(Opm::AutoDiffBlock const&) const
  0.00    288.99     0.01      315     0.00     0.05  Opm::BlackoilModelBase::variableStateExtractVars(Opm::BlackoilState const&, std::vector const&, std::vector&) const
  0.00    289.00     0.01      315     0.00     0.00  Opm::BlackoilPropsAdFromDeck::muWat(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.00    289.01     0.01      315     0.00     0.01  Opm::SaturationPropsFromDeck::relperm(int, double const*, int const*, double*, double*) const
  0.00    289.02     0.01      238     0.00     0.00  Opm::NewtonSolver::stabilizeNewton(Eigen::Array&, Eigen::Array&, double, Opm::NewtonSolver::RelaxType) const
  0.00    289.03     0.01       77     0.00     0.00  Opm::AutoDiffGrid::cellCentroidsZToEigen(UnstructuredGrid const&)
  0.00    289.04     0.01       77     0.00     0.00  Opm::BlackoilModelBase::updatePrimalVariableFromState(Opm::BlackoilState const&)
  0.00    289.05     0.01       77     0.00     0.00  Opm::BlackoilModelBase::makeConstantState(Opm::DefaultBlackoilSolutionState&) const
  0.00    289.06     0.01       29     0.00     0.03  Opm::SimulatorBase::createSolver(Wells const*)
  0.00    289.07     0.01        5     0.00     0.01  std::vector Opm::Equil::phasePressures(UnstructuredGrid const&, Opm::Equil::EquilReg const&, Opm::RegionMapping::CellRange const&, double)
  0.00    289.08     0.01        5     0.00     0.00  void Opm::Details::PhasePressure::gas(UnstructuredGrid const&, Opm::Equil::EquilReg const&, std::array const&, double, double, Opm::RegionMapping::CellRange const&, std::vector&)
  0.00    289.09     0.01        5     0.00     0.00  void Opm::Details::PhasePressure::water(UnstructuredGrid const&, Opm::Equil::EquilReg const&, std::array const&, double, double, Opm::RegionMapping::CellRange const&, std::vector&)
  0.00    289.10     0.01                             Opm::GridProperty::copyFrom(Opm::GridProperty const&, std::shared_ptr)
  0.00    289.11     0.01                             Opm::EclipseWriter::writeTimeStep(Opm::SimulatorTimerInterface const&, Opm::SimulatorState const&, Opm::WellState const&)
  0.00    289.12     0.01                             Opm::EclipseWriter::EclipseWriter(Opm::parameter::ParameterGroup const&, std::shared_ptr, Opm::PhaseUsage const&, int, int const*)
  0.00    289.13     0.01                             Opm::ParserKeyword::validNameStart(std::string const&)
  0.00    289.14     0.01                             Opm::DeckDoubleItem::push_back(std::deque)
  0.00    289.15     0.01                             Opm::DeckDoubleItem::push_back(double)
  0.00    289.16     0.01                             std::shared_ptr Opm::ParserItemScan(Opm::ParserDoubleItem const*, std::shared_ptr)
  0.00    289.17     0.01                             Opm::DeckItem::DeckItem(std::string const&, bool)
  0.00    289.18     0.01                             boost::range_iterator::type boost::range_detail::range_begin(std::string&)
  0.00    289.19     0.01                             boost::exception_detail::clone_base::clone_base()
  0.00    289.20     0.01                             int boost::math::detail::signbit_impl(double, boost::math::detail::native_tag const&)
  0.00    289.21     0.01                             void boost::algorithm::trim_right_if(std::string&, boost::algorithm::detail::is_classifiedF)
  0.00    289.22     0.01                             __gnu_cxx::__normal_iterator boost::algorithm::detail::trim_end_iter_select(__gnu_cxx::__normal_iterator, __gnu_cxx::__normal_iterator, boost::algorithm::detail::is_classifiedF, std::bidirectional_iterator_tag)
  0.00    289.23     0.01                             void __gnu_cxx::new_allocator::destroy(std::string*)
  0.00    289.24     0.01                             _ZN9__gnu_cxx13new_allocatorISsE9constructISsIRKSsEEEvPT_DpOT0_
  0.00    289.25     0.01                             _ZN9__gnu_cxx13new_allocatorISt23_Sp_counted_ptr_inplaceIN3Opm13DeckFloatItemESaIS3_ELNS_12_Lock_policyE2EEE9constructIS6_IKS4_RKSsbEEEvPT_DpOT0_
  0.00    289.26     0.01                             __gnu_cxx::__normal_iterator::difference_type __gnu_cxx::operator-(__gnu_cxx::__normal_iterator const&, __gnu_cxx::__normal_iterator const&)
  0.00    289.27     0.01                             bool __gnu_cxx::operator!=(__gnu_cxx::__normal_iterator const&, __gnu_cxx::__normal_iterator const&)
  0.00    289.28     0.01                             Opm::EclipseGrid::getCartesianSize() const
  0.00    289.29     0.01                             Opm::GridProperty::iget(unsigned long) const
  0.00    289.30     0.01                             Opm::PvtConstCompr::mu(int, int const*, double const*, double const*, double const*, double*) const
  0.00    289.31     0.01                             double Opm::EndpointInitializer::selectValue(std::vector const&, int, std::string const&, double, double, bool) const
  0.00    289.32     0.01                             double Opm::EndpointInitializer::selectValue(std::vector const&, int, std::string const&, double, double, bool) const
  0.00    289.33     0.01                             Opm::RockCompressibility::isActive() const
  0.00    289.34     0.01                             Opm::ThermalOilPvtWrapper::mu(int, int const*, double const*, double const*, double const*, Opm::PhasePresence const*, double*, double*, double*) const
  0.00    289.35     0.01                             Opm::GridPropertyPostProcessor::InitPORV::apply(std::vector&) const
  0.00    289.36     0.01                             Opm::ImbnumEndpointInitializer::imbnumApply(std::vector&, std::string const&, std::vector const&, bool) const
  0.00    289.37     0.01                             Opm::Parser::tryParseKeyword(std::shared_ptr) const
  0.00    289.38     0.01                             Opm::Dimension::convertRawToSi(double) const
  0.00    289.39     0.01                             Opm::TransMult::getMultiplier(unsigned long, Opm::FaceDir::DirEnum) const
  0.00    289.40     0.01                             __gnu_cxx::__normal_iterator::base() const
  0.00    289.41     0.01                             std::__shared_ptr::operator->() const
  0.00    289.42     0.01                             std::_Bit_reference::operator bool() const
  0.00    289.43     0.01                             std::_Rb_tree_iterator::operator*() const
  0.00    289.44     0.01                             std::map::at(Opm::FaceDir::DirEnum const&) const
  0.00    289.45     0.01                             std::vector::operator[](unsigned long) const
  0.00    289.46     0.01                             std::vector::operator[](unsigned long) const
  0.00    289.47     0.01                             std::allocator::allocator(std::allocator const&)
  0.00    289.48     0.01                             char* std::string::_S_construct_aux(boost::transform_iterator, boost::transform_iterator, std::allocator const&, std::__false_type)
  0.00    289.49     0.01                             std::_Head_base::_Head_base(double&)
  0.00    289.50     0.01                             std::shared_ptr::shared_ptr(Opm::ParserState*)
  0.00    289.51     0.01                             std::shared_ptr::~shared_ptr()
  0.00    289.52     0.01                             std::_Tuple_impl::_Tuple_impl(std::_Tuple_impl&&)
  0.00    289.53     0.01                             std::_Tuple_impl::_Tuple_impl(double&, double&, double&)
  0.00    289.54     0.01                             std::char_traits::eq(char const&, char const&)
  0.00    289.55     0.01                             std::_Vector_base::_M_allocate(unsigned long)
  0.00    289.56     0.01                             std::__shared_ptr::__shared_ptr(std::__shared_ptr const&)
  0.00    289.57     0.01                             std::_Bit_iterator::operator++(int)
  0.00    289.58     0.01                             std::__shared_count::__shared_count(Opm::DeckRecord*)
  0.00    289.59     0.01                             std::_Deque_iterator::operator++()
  0.00    289.60     0.01                             std::_Rb_tree_node_base::_S_maximum(std::_Rb_tree_node_base*)
  0.00    289.61     0.01                             std::_Bit_const_iterator::_Bit_const_iterator(std::_Bit_iterator const&)
  0.00    289.62     0.01                             Opm::MULTREGTRecord* std::__uninitialized_copy::__uninit_copy(std::move_iterator, std::move_iterator, Opm::MULTREGTRecord*)
  0.00    289.63     0.01                             std::pair::operator=(std::pair&&)
  0.00    289.64     0.01                             std::deque::_M_destroy_data(std::_Deque_iterator, std::_Deque_iterator, std::allocator const&)
  0.00    289.65     0.01                             void std::deque::_M_push_front_aux(std::string const&)
  0.00    289.66     0.01                             std::deque::front()
  0.00    289.67     0.01                             std::deque::push_back(std::string const&)
  0.00    289.68     0.01                             std::tuple::tuple(std::string const&)
  0.00    289.69     0.01                             std::vector::~vector()
  0.00    289.70     0.01                             std::vector::operator=(std::vector const&)
  0.00    289.71     0.01                             std::vector::operator[](unsigned long)
  0.00    289.72     0.01                             std::vector::vector()
  0.00    289.73     0.01                             std::_Rb_tree::_S_left(std::_Rb_tree_node_base const*)
  0.00    289.74     0.01                             std::_Rb_tree::_S_right(std::_Rb_tree_node_base*)
  0.00    289.75     0.01                             std::_Rb_tree::_M_get_insert_hint_unique_pos(std::_Rb_tree_const_iterator, std::string const&)
  0.00    289.76     0.01                             std::_Rb_tree::_S_left(std::_Rb_tree_node_base*)
  0.00    289.77     0.01                             std::_Rb_tree::_S_right(std::_Rb_tree_node_base*)
  0.00    289.78     0.01                             std::_Rb_tree::_S_maximum(std::_Rb_tree_node_base*)
  0.00    289.79     0.01                             std::_Rb_tree::_M_end()
  0.00    289.80     0.01                             std::_Rb_tree::_S_key(std::_Rb_tree_node const*)
  0.00    289.81     0.01                             std::iterator::iterator()
  0.00    289.82     0.01                             std::_Niter_base::iterator_type std::__niter_base(std::_Bit_iterator)
  0.00    289.83     0.01                             std::_Bit_iterator std::__copy_move_a2(std::_Bit_const_iterator, std::_Bit_const_iterator, std::_Bit_iterator)
  0.00    289.84     0.01                             std::shared_ptr std::allocate_shared(std::allocator const&, std::string const&, bool&&)
  0.00    289.85     0.01                             std::__deque_buf_size(unsigned long)
  0.00    289.86     0.01                             std::string* std::uninitialized_copy(std::move_iterator, std::move_iterator, std::string*)
  0.00    289.87     0.01                             std::pow(long double, long double)
  0.00    289.88     0.01                             std::isinf(double)
  0.00    289.89     0.01                             double& std::forward(std::remove_reference::type&)
  0.00    289.90     0.01                             std::signbit(double)
  0.00    289.91     0.01                             __gnu_cxx::__enable_if::__type std::__fill_a(double*, double*, double const&)
  0.00    289.92     0.01                             std::isfinite(double)
  0.00    289.93     0.01                             bool std::operator==(std::move_iterator const&, std::move_iterator const&)
  0.00    289.94     0.01                             bool std::operator< (std::pair const&, std::pair const&)
  0.00    289.95     0.01                             operator new(unsigned long, void*)
  0.00    289.96     0.01                             assignPointNumbers
  0.00    289.97     0.01                             compare
  0.00    289.98     0.01                             copy_and_permute_zcorn
  0.00    289.99     0.01                             cross
  0.00    290.00     0.01                             get_zcorn_sign
  0.00    290.01     0.01                             linearindex
  0.00    290.02     0.01                             tpfa_trans_compute
  0.00    290.02     0.01    17538     0.00     0.00  Opm::AutoDiffBlock Opm::operator*(Opm::AutoDiffBlock::M const&, Opm::AutoDiffBlock const&)
  0.00    290.03     0.01     1099     0.00     0.00  std::vector::operator=(std::vector const&)
  0.00    290.03     0.01      240     0.00     0.00  UMFPack::decompose()
  0.00    290.04     0.01                             void printmatrix(std::ostream&, BCRSMatrix const&, std::string, std::string, int, int)
  0.00    290.04     0.01                             SLList::~SLList()
  0.00    290.05     0.01                             std::_Sp_counted_deleter::_M_dispose()
  0.00    290.05     0.00  5238569     0.00     0.00  std::_Rb_tree::_M_get_insert_unique_pos(unsigned long const&)
  0.00    290.05     0.00  1724461     0.00     0.00  std::vector::push_back(double const&)
  0.00    290.05     0.00   516484     0.00     0.00  std::vector::push_back(int const&)
  0.00    290.05     0.00   429069     0.00     0.00  std::basic_string std::operator+(char const*, std::basic_string const&)
  0.00    290.05     0.00   419376     0.00     0.00  Eigen::SparseMatrix::~SparseMatrix()
  0.00    290.05     0.00   382037     0.00     0.00  Eigen::SparseMatrix::SparseMatrix(int, int)
  0.00    290.05     0.00   374171     0.00     0.00  Opm::SatFuncGwseg::evalPc(double const*, double*, Opm::EPSTransforms const*) const
  0.00    290.05     0.00   218955     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00   213693     0.00     0.00  Eigen::SparseMatrix::operator=(Eigen::SparseMatrix const&)
  0.00    290.05     0.00   143148     0.00     0.00  Eigen::SparseMatrix::resize(int, int)
  0.00    290.05     0.00   125189     0.00     0.00  double* Eigen::internal::conditional_aligned_new_auto(unsigned long)
  0.00    290.05     0.00   120575     0.00     0.00  std::_Sp_counted_base::~_Sp_counted_base()
  0.00    290.05     0.00   108920     0.00     0.00  Opm::PvtConstCompr::B(int, int const*, double const*, double const*, double const*, double*) const
  0.00    290.05     0.00   108920     0.00     0.00  Opm::PvtConstCompr::R(int, int const*, double const*, double const*, double*) const
  0.00    290.05     0.00    92792     0.00     0.00  Opm::SaturationPropsFromDeck::swatInitScaling(int, double, double&)
  0.00    290.05     0.00    87920     0.00     0.00  std::__shared_count::operator=(std::__shared_count const&)
  0.00    290.05     0.00    48441     0.00     0.00  Opm::Equil::Miscibility::RvSatAtContact::operator()(double, double, double, double) const
  0.00    290.05     0.00    48441     0.00     0.00  Opm::Equil::Miscibility::RsVD::operator()(double, double, double, double) const
  0.00    290.05     0.00    44431     0.00     0.00  Opm::BlackoilPropsAdFromDeck::porosity() const
  0.00    290.05     0.00    44431     0.00     0.00  std::_Rb_tree::_M_get_insert_hint_unique_pos(std::_Rb_tree_const_iterator, int const&)
  0.00    290.05     0.00    44100     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1434]
  0.00    290.05     0.00    43290     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1437]
  0.00    290.05     0.00    37800     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.565]
  0.00    290.05     0.00    33723     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1431]
  0.00    290.05     0.00    31673     0.00     0.00  std::vector::vector(unsigned long, std::allocator const&)
  0.00    290.05     0.00    28902     0.00     0.00  MatrixAdapter::getmat() const
  0.00    290.05     0.00    19758     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1432]
  0.00    290.05     0.00    19370     0.00     0.00  Eigen::internal::CompressedStorage::resize(unsigned long, float)
  0.00    290.05     0.00    17830     0.00     0.00  Eigen::SparseMatrix* std::__uninitialized_copy::__uninit_copy(Eigen::SparseMatrix*, Eigen::SparseMatrix*, Eigen::SparseMatrix*)
  0.00    290.05     0.00    16906     0.00     0.00  Opm::Details::convertSats(std::vector const&)
  0.00    290.05     0.00    15914     0.00     0.00  Opm::AutoDiffBlock::AutoDiffBlock(Opm::AutoDiffBlock const&)
  0.00    290.05     0.00    14636     0.00     0.00  (anonymous namespace)::ParmetisDuneIndexMap::~ParmetisDuneIndexMap()
  0.00    290.05     0.00    14005     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00    13664     0.00     0.00  std::_Sp_counted_deleter::_M_dispose()
  0.00    290.05     0.00    12939     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00    12624     0.00     0.00  Opm::AutoDiffBlock::constant(Eigen::Array const&, std::vector const&)
  0.00    290.05     0.00    12030     0.00     0.00  Opm::Equil::DensityCalculator::operator()(double, double, std::vector const&) const
  0.00    290.05     0.00     9371     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1430]
  0.00    290.05     0.00     9371     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrixBase::assign(Eigen::SparseDiagonalProduct const&)
  0.00    290.05     0.00     8505     0.00     0.00  Opm::AutoDiffBlock Opm::operator*(Opm::AutoDiffBlock::V const&, Opm::AutoDiffBlock const&)
  0.00    290.05     0.00     8160     0.00     0.00  Amg::Aggregator::mergeNeighbour(unsigned long const&, Amg::AggregatesMap const&) const
  0.00    290.05     0.00     7962     0.00     0.00  void std::vector::emplace_back(double&&)
  0.00    290.05     0.00     6645     0.00     0.00  __gnu_cxx::__enable_if::__type std::operator==(std::basic_string const&, std::basic_string const&)
  0.00    290.05     0.00     6476     0.00     0.00  Opm::(anonymous namespace)::recoverVariable(Opm::AutoDiffBlock const&, Eigen::Array const&, int)
  0.00    290.05     0.00     6000     0.00     0.00  Eigen::SparseMatrix::SparseMatrix(Eigen::SparseMatrix const&)
  0.00    290.05     0.00     5886     0.00     0.00  UMFPack::apply(BlockVector&, BlockVector&, InverseOperatorResult&)
  0.00    290.05     0.00     5383     0.00     0.00  void std::vector::_M_emplace_back_aux(std::string const&)
  0.00    290.05     0.00     5354     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00     5262     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1429]
  0.00    290.05     0.00     4971     0.00     0.00  std::vector::operator=(std::vector const&)
  0.00    290.05     0.00     4544     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00     4002     0.00     0.00  Opm::AutoDiffBlock Opm::subset(Opm::AutoDiffBlock const&, std::vector const&)
  0.00    290.05     0.00     3935     0.00     0.00  Opm::Details::RK4IVP::operator()(double) const
  0.00    290.05     0.00     3825     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00     3780     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00     3674     0.00     0.00  Opm::BlackoilPropsAdFromDeck::phaseUsage() const
  0.00    290.05     0.00     3594     0.00     0.00  Opm::BlackoilPropsAdFromDeck::numPhases() const
  0.00    290.05     0.00     3381     0.00     0.00  Opm::SimulatorTimerInterface::reportStepNum() const
  0.00    290.05     0.00     3318     0.00     0.00  Eigen::Array::Array(int const&, int const&)
  0.00    290.05     0.00     3123     0.00     0.00  Amg::Hierarchy::Hierarchy(BlockVector*)
  0.00    290.05     0.00     3123     0.00     0.00  Amg::Hierarchy::~Hierarchy()
  0.00    290.05     0.00     3123     0.00     0.00  SeqILU0::pre(BlockVector&, BlockVector&)
  0.00    290.05     0.00     3123     0.00     0.00  SeqILU0::post(BlockVector&)
  0.00    290.05     0.00     3123     0.00     0.00  void Amg::MatrixHierarchy::coarsenVector(Amg::Hierarchy&) const
  0.00    290.05     0.00     2520     0.00     0.00  Opm::AutoDiffBlock Opm::operator-(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock::V const&)
  0.00    290.05     0.00     2520     0.00     0.00  Opm::Selector::select(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&) const
  0.00    290.05     0.00     2400     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00     2236     0.00     0.00  Opm::NewtonIterationBlackoilCPR::parallelInformation() const
  0.00    290.05     0.00     2234     0.00     0.00  std::vector::vector(unsigned long, Opm::AutoDiffBlock const&, std::allocator const&)
  0.00    290.05     0.00     2121     0.00     0.00  Opm::BlackoilModelBase::fluidReciprocFVF(int, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00     2066     0.00     0.00  Opm::AutoDiffBlock* std::__uninitialized_copy::__uninit_copy(Opm::AutoDiffBlock*, Opm::AutoDiffBlock*, Opm::AutoDiffBlock*)
  0.00    290.05     0.00     2066     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00     1912     0.00     0.00  Eigen::SparseMatrix::SparseMatrix()
  0.00    290.05     0.00     1890     0.00     0.00  Opm::AutoDiffBlock::M Opm::(anonymous namespace)::constructSupersetSparseMatrix(int, Opm::Span const&)
  0.00    290.05     0.00     1881     0.00     0.00  Opm::AutoDiffBlock Opm::superset(Opm::AutoDiffBlock const&, std::vector const&, int)
  0.00    290.05     0.00     1795     0.00     0.00  Opm::detail::constraintBroken(std::vector const&, std::vector const&, int, int, WellType const&, WellControls const*, int)
  0.00    290.05     0.00     1652     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrixBase::assign(Eigen::SparseMatrix const&)
  0.00    290.05     0.00     1604     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&) [clone .constprop.1433]
  0.00    290.05     0.00     1521     0.00     0.00  SeqScalarProduct::~SeqScalarProduct()
  0.00    290.05     0.00     1502     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  0.00    290.05     0.00     1502     0.00     0.00  void Eigen::SparseMatrixBase::assignGeneric(Eigen::SparseView const&)
  0.00    290.05     0.00     1502     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrixBase::assign(Eigen::SparseView const&)
  0.00    290.05     0.00     1502     0.00     0.00  Eigen::Block& Eigen::BlockImpl::operator=(Eigen::SparseMatrixBase const&)
  0.00    290.05     0.00     1268     0.00     0.00  double* std::__copy_move::__copy_m(double const*, double const*, double*)
  0.00    290.05     0.00     1260     0.00     0.00  void std::vector::_M_emplace_back_aux(Opm::AutoDiffBlock&&)
  0.00    290.05     0.00     1260     0.00     0.00  void std::vector::_M_emplace_back_aux(int&&)
  0.00    290.05     0.00     1200     0.00     0.00  BCRSMatrix::allocateData()
  0.00    290.05     0.00     1200     0.00     0.00  SeqILU0::~SeqILU0()
  0.00    290.05     0.00     1154     0.00     0.00  std::_Rb_tree::_M_get_insert_unique_pos(std::string const&)
  0.00    290.05     0.00     1099     0.00     0.00  Opm::BlackoilPropsAdFromDeck::surfaceDensity(int) const
  0.00    290.05     0.00     1041     0.00     0.00  Opm::CPRPreconditioner::solveElliptic(BlockVector&, BlockVector&)
  0.00    290.05     0.00     1041     0.00     0.00  Amg::AMG::post(BlockVector&)
  0.00    290.05     0.00     1030     0.00     0.00  Opm::BlackoilPropsAdFromDeck::bGas(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00     1030     0.00     0.00  Opm::BlackoilPropsAdFromDeck::bOil(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00      960     0.00     0.00  MatrixAdapter::~MatrixAdapter()
  0.00    290.05     0.00      960     0.00     0.00  std::vector::push_back(Opm::AutoDiffBlock const&)
  0.00    290.05     0.00      956     0.00     0.00  Eigen::UmfPackLU::UmfPackLU(Eigen::SparseMatrix const&)
  0.00    290.05     0.00      956     0.00     0.00  Eigen::UmfPackLU::~UmfPackLU()
  0.00    290.05     0.00      945     0.00     0.00  Opm::detail::infinityNorm(Opm::AutoDiffBlock const&, boost::any const&)
  0.00    290.05     0.00      945     0.00     0.00  Opm::Selector::Selector(Eigen::Array const&, Opm::Selector::CriterionForLeftElement)
  0.00    290.05     0.00      945     0.00     0.00  Opm::Selector::~Selector()
  0.00    290.05     0.00      945     0.00     0.00  Eigen::Array Opm::superset(Eigen::Array const&, Opm::Span const&, int)
  0.00    290.05     0.00      945     0.00     0.00  Opm::BlackoilModelBase::fluidViscosity(int, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00      944     0.00     0.00  void Amg::Aggregator::growIsolatedAggregate(unsigned long const&, Amg::AggregatesMap const&, Amg::CoarsenCriterion const&)
  0.00    290.05     0.00      944     0.00     0.00  Amg::Aggregator::nonisoNeighbourAggregate(unsigned long const&, Amg::AggregatesMap const&, SLList&) const
  0.00    290.05     0.00      897     0.00     0.01  Opm::BlackoilPropsAdFromDeck::rsSat(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.00    290.05     0.00      897     0.00     0.01  Opm::BlackoilPropsAdFromDeck::rvSat(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&) const
  0.00    290.05     0.00      824     0.00     0.00  Opm::AutoDiffBlock Opm::operator-(Opm::AutoDiffBlock::V const&, Opm::AutoDiffBlock const&)
  0.00    290.05     0.00      775     0.00     0.00  Opm::AutoDiffBlock Opm::operator+(Opm::AutoDiffBlock::V const&, Opm::AutoDiffBlock const&)
  0.00    290.05     0.00      765     0.00     0.00  std::_Rb_tree_iterator std::_Rb_tree::_M_emplace_hint_unique<std::piecewise_construct_t const&, std::tuple, std::tuple<> >(std::_Rb_tree_const_iterator, std::piecewise_construct_t const&, std::tuple&&, std::tuple<>&&)
  0.00    290.05     0.00      720     0.00     0.00  BCRSMatrix::CreateIterator::CreateIterator(BCRSMatrix&, unsigned long)
  0.00    290.05     0.00      720     0.00     0.00  Eigen::SparseMatrix::~SparseMatrix()
  0.00    290.05     0.00      720     0.00     0.00  std::_Sp_counted_deleter::_M_destroy()
  0.00    290.05     0.00      720     0.00     0.00  std::_Sp_counted_deleter::_M_dispose()
  0.00    290.05     0.00      720     0.00     0.00  std::_Rb_tree::~_Rb_tree()
  0.00    290.05     0.00      630     0.00     0.00  Eigen::PlainObjectBase::resize(long, long)
  0.00    290.05     0.00      630     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.00    290.05     0.00      581     0.00     0.00  void std::vector::_M_emplace_back_aux(Opm::PerfData const&)
  0.00    290.05     0.00      553     0.00     0.01  Opm::BlackoilModelBase::fluidRsSat(Eigen::Array const&, Eigen::Array const&, std::vector const&) const
  0.00    290.05     0.00      553     0.00     0.01  Opm::BlackoilModelBase::fluidRvSat(Eigen::Array const&, Eigen::Array const&, std::vector const&) const
  0.00    290.05     0.00      543     0.00     0.00  std::vector::vector(std::vector const&)
  0.00    290.05     0.00      480     0.00     0.00  BCRSMatrix::~BCRSMatrix()
  0.00    290.05     0.00      480     0.00     0.00  BlockVector::BlockVector(unsigned long)
  0.00    290.05     0.00      480     0.00     0.00  void Eigen::internal::sparse_solve_retval_base::defaultEvalTo(Eigen::SparseMatrix&) const
  0.00    290.05     0.00      480     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      480     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      480     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      480     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      480     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00      480     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00      476     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.00    290.05     0.00      476     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.00    290.05     0.00      476     0.00     0.01  Opm::BlackoilModelBase::computeGasPressure(Eigen::Array const&, Eigen::Array const&, Eigen::Array const&, Eigen::Array const&) const
  0.00    290.05     0.00      392     0.00     0.00  Opm::DefaultBlackoilSolutionState::~DefaultBlackoilSolutionState()
  0.00    290.05     0.00      384     0.00     0.00  boost::date_time::gregorian_calendar_base::from_day_number(unsigned int)
  0.00    290.05     0.00      373     0.00     0.00  Eigen::Array& Eigen::PlainObjectBase::lazyAssign(Eigen::DenseBase const&)
  0.00    290.05     0.00      366     0.00     0.00  std::_Rb_tree::find(std::string const&) const
  0.00    290.05     0.00      357     0.00     0.00  std::pair::~pair()
  0.00    290.05     0.00      315     0.00     0.01  Opm::BlackoilModelBase::addWellControlEq(Opm::DefaultBlackoilSolutionState const&, Opm::WellStateFullyImplicitBlackoil const&, Eigen::Array const&)
  0.00    290.05     0.00      315     0.00     0.14  Opm::BlackoilModelBase::addWellEq(Opm::DefaultBlackoilSolutionState const&, Opm::WellStateFullyImplicitBlackoil&, Eigen::Array&)
  0.00    290.05     0.00      315     0.00     0.00  Opm::DefaultBlackoilSolutionState::DefaultBlackoilSolutionState(int)
  0.00    290.05     0.00      315     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.00    290.05     0.00      315     0.00     0.05  Opm::BlackoilModelBase::variableState(Opm::BlackoilState const&, Opm::WellStateFullyImplicitBlackoil const&) const
  0.00    290.05     0.00      315     0.00     0.04  Opm::BlackoilModelBase::computeRelPerm(Opm::DefaultBlackoilSolutionState const&) const
  0.00    290.05     0.00      315     0.00     0.02  Opm::BlackoilModelBase::computePressures(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&) const
  0.00    290.05     0.00      315     0.00     0.00  Opm::BlackoilModelBase::updateWellControls(Opm::WellStateFullyImplicitBlackoil&) const
  0.00    290.05     0.00      315     0.00     0.00  Opm::BlackoilModelBase::computeResidualNorms() const
  0.00    290.05     0.00      315     0.00     0.00  Opm::BlackoilPropsAdFromDeck::muGas(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00      315     0.00     0.00  Opm::BlackoilPropsAdFromDeck::muOil(Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, Opm::AutoDiffBlock const&, std::vector const&, std::vector const&) const
  0.00    290.05     0.00      315     0.00     0.00  void std::vector::_M_emplace_back_aux(Eigen::Array const&)
  0.00    290.05     0.00      315     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00      315     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00      315     0.00     0.00  std::vector::vector(double const*, double const*, std::allocator const&)
  0.00    290.05     0.00      276     0.00     0.00  std::vector::resize(unsigned long, double const&)
  0.00    290.05     0.00      269     0.00     0.00  std::vector::vector(unsigned long, std::allocator const&)
  0.00    290.05     0.00      256     0.00     0.00  void std::vector::_M_emplace_back_aux(std::vector&&)
  0.00    290.05     0.00      255     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00      248     0.00     0.00  std::vector::vector(std::initializer_list, std::allocator const&)
  0.00    290.05     0.00      246     0.00     0.01  void Opm::RateConverter::SurfaceToReservoirVoidage::calcCoeff(std::vector const&, int, std::vector&)
  0.00    290.05     0.00      240     0.00     0.00  Opm::CPRPreconditioner::pre(BlockVector&, BlockVector&)
  0.00    290.05     0.00      240     0.00     0.00  Opm::CPRPreconditioner::~CPRPreconditioner()
  0.00    290.05     0.00      240     0.00     0.00  ColCompMatrix::free()
  0.00    290.05     0.00      240     0.00     0.00  void copyToColCompMatrix(ColCompMatrixInitializer&, MatrixRowSet const&)
  0.00    290.05     0.00      240     0.00     0.00  ColCompMatrixInitializer::allocate()
  0.00    290.05     0.00      240     0.00     0.00  Amg::MatrixHierarchy::~MatrixHierarchy()
  0.00    290.05     0.00      240     0.00     0.00  Amg::AMG::~AMG()
  0.00    290.05     0.00      240     0.00     0.00  Amg::AMG::~AMG()
  0.00    290.05     0.00      240     0.00     0.00  Amg::Hierarchy::~Hierarchy()
  0.00    290.05     0.00      240     0.00     0.00  UMFPack::UMFPack(BCRSMatrix const&, int, bool)
  0.00    290.05     0.00      240     0.00     0.00  UMFPack::~UMFPack()
  0.00    290.05     0.00      240     0.00     0.00  Eigen::SparseMatrix::resize(int, int)
  0.00    290.05     0.00      240     0.00     0.00  Eigen::SparseMatrix::SparseMatrix(int, int)
  0.00    290.05     0.00      240     0.00     0.00  Eigen::SparseMatrix& Eigen::SparseMatrix::operator=(Eigen::SparseMatrixBase const&)
  0.00    290.05     0.00      240     0.00     0.36  void Opm::NewtonIterationBlackoilCPR::constructPreconditionerAndSolve(MatrixAdapter&, Opm::DuneMatrix&, BlockVector&, BlockVector&, Amg::SequentialInformation const&, Amg::SequentialInformation const&, InverseOperatorResult&) const
  0.00    290.05     0.00      240     0.00     0.00  double Opm::parameter::ParameterGroup::getDefault(std::string const&, double const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00      240     0.00     0.00  bigunsignedint::todouble() const
  0.00    290.05     0.00      240     0.00     0.00  ColCompMatrixInitializer::calcColstart() const
  0.00    290.05     0.00      240     0.00     0.00  ColCompMatrixInitializer::createMatrix() const
  0.00    290.05     0.00      240     0.00     0.00  void std::__shared_ptr::reset(UMFPack*)
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00      240     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00      240     0.00     0.00  void std::list::_M_insert(std::_List_iterator, Amg::AggregatesMap* const&)
  0.00    290.05     0.00      239     0.00     0.00  Opm::CPRPreconditioner::post(BlockVector&)
  0.00    290.05     0.00      238     0.00     0.00  Eigen::Array::Array(Eigen::ArrayBase const&)
  0.00    290.05     0.00      238     0.00     0.00  Opm::NewtonIterationBlackoilCPR::iterations() const
  0.00    290.05     0.00      222     0.00     0.00  unsigned long* std::__copy_move::__copy_m(unsigned long const*, unsigned long const*, unsigned long*)
  0.00    290.05     0.00      213     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00      202     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00      194     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00      175     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00      173     0.00     0.00  std::pair std::_Hashtable::_M_emplace(std::integral_constant, std::pair&&)
  0.00    290.05     0.00      173     0.00     0.00  std::_Hashtable::_M_insert_unique_node(unsigned long, unsigned long, std::__detail::_Hash_node*)
  0.00    290.05     0.00      161     0.00     0.00  std::vector::vector(unsigned long, double const&, std::allocator const&)
  0.00    290.05     0.00      160     0.00     0.00  std::_Hashtable::find(std::string const&) const
  0.00    290.05     0.00      160     0.00     0.00  std::_Rb_tree_iterator std::_Rb_tree::_M_emplace_hint_unique<std::piecewise_construct_t const&, std::tuple, std::tuple<> >(std::_Rb_tree_const_iterator, std::piecewise_construct_t const&, std::tuple&&, std::tuple<>&&)
  0.00    290.05     0.00      154     0.00     0.00  Eigen::Array Opm::subset(Eigen::Array const&, std::vector const&)
  0.00    290.05     0.00      154     0.00     0.00  void std::vector::_M_assign_aux(double const*, double const*, std::forward_iterator_tag)
  0.00    290.05     0.00      135     0.00     0.00  std::_Rb_tree::_M_copy(std::_Rb_tree_node const*, std::_Rb_tree_node*)
  0.00    290.05     0.00      129     0.00     0.00  Opm::SingleRecordTable::~SingleRecordTable()
  0.00    290.05     0.00      129     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00      127     0.00     0.00  boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day)
  0.00    290.05     0.00      109     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00      105     0.00     0.00  Opm::BlackoilOutputWriter::writeTimeStep(Opm::SimulatorTimerInterface const&, Opm::SimulatorState const&, Opm::WellState const&)
  0.00    290.05     0.00      103     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00       95     0.00     0.00  Opm::SimulatorTimerInterface::currentDateTime() const
  0.00    290.05     0.00       95     0.00     0.00  Opm::SimulatorTimerInterface::currentPosixTime() const
  0.00    290.05     0.00       87     0.00     0.00  Opm::BlackoilModelBase::ReservoirResidualQuant::ReservoirResidualQuant()
  0.00    290.05     0.00       77     0.00     3.45  Opm::NewtonSolver::step(double, Opm::BlackoilState&, Opm::WellStateFullyImplicitBlackoil&)
  0.00    290.05     0.00       77     0.00     0.03  Opm::BlackoilModelBase::computeWellConnectionPressures(Opm::DefaultBlackoilSolutionState const&, Opm::WellStateFullyImplicitBlackoil const&)
  0.00    290.05     0.00       77     0.00     0.48  Opm::BlackoilModelBase::assemble(Opm::BlackoilState const&, Opm::WellStateFullyImplicitBlackoil&, bool)
  0.00    290.05     0.00       77     0.00     0.00  Opm::WellDensitySegmented::computeConnectionPressureDelta(Wells const&, Opm::WellStateFullyImplicitBlackoil const&, Opm::PhaseUsage const&, std::vector const&, std::vector const&, std::vector const&, std::vector const&, std::vector const&, double)
  0.00    290.05     0.00       77     0.00     0.00  Opm::DefaultBlackoilSolutionState::DefaultBlackoilSolutionState(Opm::DefaultBlackoilSolutionState const&)
  0.00    290.05     0.00       77     0.00     0.00  Opm::LinearisedBlackoilResidual::sizeNonLinear() const
  0.00    290.05     0.00       77     0.00     0.00  std::vector::vector(std::vector const&)
  0.00    290.05     0.00       69     0.00     0.00  int Opm::parameter::ParameterGroup::getDefault(std::string const&, int const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00       68     0.00     0.00  void Opm::SaturationPropsFromDeck::initEPSKey(std::shared_ptr, std::shared_ptr, int, int const*, double* const&, int, std::string const&, std::vector&)
  0.00    290.05     0.00       68     0.00     0.00  int* std::__copy_move::__copy_m(int const*, int const*, int*)
  0.00    290.05     0.00       62     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00       59     0.00     0.00  Opm::WellStateFullyImplicitBlackoil::~WellStateFullyImplicitBlackoil()
  0.00    290.05     0.00       59     0.00     0.00  std::vector::_M_fill_insert(__gnu_cxx::__normal_iterator, unsigned long, int const&)
  0.00    290.05     0.00       58     0.00     0.00  Eigen::internal::assign_impl::run(Eigen::SelfCwiseBinaryOp&, Eigen::Array const&)
  0.00    290.05     0.00       38     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00       35     0.00     0.00  std::string Opm::parameter::ParameterGroup::getDefault(std::string const&, std::string const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00       32     0.00     0.00  std::_Rb_tree::find(std::string const&) const
  0.00    290.05     0.00       32     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00       32     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00       32     0.00     0.00  std::vector::_M_fill_assign(unsigned long, int const&)
  0.00    290.05     0.00       30     0.00     0.00  Opm::BlackoilPropsAdFromDeck::permeability() const
  0.00    290.05     0.00       29     0.00     0.00  Opm::NewtonSolver::SolverParameters::SolverParameters(Opm::parameter::ParameterGroup const&)
  0.00    290.05     0.00       29     0.00     0.00  void Opm::WellsManager::createWellsFromSpecs(std::vector&, unsigned long, Opm::UgGridHelpers::SparseTableView const&, int const*, double const*, int, std::vector&, std::vector&, std::map&, Opm::PhaseUsage const&, std::map const&, double const*, Opm::GridPropertyAccess::Compressed const&, std::vector&)
  0.00    290.05     0.00       29     0.00     0.00  void Opm::WellsManager::init(std::shared_ptr, unsigned long, int, int const*, int const*, int, Opm::UgGridHelpers::SparseTableView const&, double const*, double const*)
  0.00    290.05     0.00       29     0.00     0.00  Opm::BlackoilState::~BlackoilState()
  0.00    290.05     0.00       29     0.00     0.01  Opm::RateConverter::SurfaceToReservoirVoidage::calcRmax()
  0.00    290.05     0.00       29     0.00     0.08  Opm::SimulatorBase::computeRESV(unsigned long, Wells const*, Opm::BlackoilState const&, Opm::WellStateFullyImplicitBlackoil&)
  0.00    290.05     0.00       29     0.00     0.00  Opm::SimFIBODetails::resvWells(Wells const*, unsigned long, std::unordered_map const&)
  0.00    290.05     0.00       29     0.00     0.01  Opm::BlackoilModelBase::WellOps::WellOps(Wells const*)
  0.00    290.05     0.00       29     0.00     0.03  Opm::BlackoilModelBase::BlackoilModelBase(Opm::BlackoilModelParameters const&, UnstructuredGrid const&, Opm::BlackoilPropsAdInterface const&, Opm::DerivedGeology const&, Opm::RockCompressibility const*, Wells const*, Opm::NewtonIterationBlackoilInterface const&, bool, bool, bool)
  0.00    290.05     0.00       29     0.00     0.00  Opm::phaseUsageFromDeck(std::shared_ptr)
  0.00    290.05     0.00       29     0.00     9.16  void Opm::AdaptiveTimeStepping::stepImpl(Opm::SimulatorTimer const&, Opm::NewtonSolver&, Opm::BlackoilState&, Opm::WellStateFullyImplicitBlackoil&, Opm::OutputWriter*)
  0.00    290.05     0.00       29     0.00     0.00  Opm::BlackoilModelParameters::BlackoilModelParameters(Opm::parameter::ParameterGroup const&)
  0.00    290.05     0.00       29     0.00     0.00  Opm::BlackoilPropsAdFromDeck::updateSatHyst(std::vector const&, std::vector const&)
  0.00    290.05     0.00       29     0.00     0.00  Opm::SaturationPropsFromDeck::updateSatHyst(int, int const*, double const*)
  0.00    290.05     0.00       29     0.00     0.00  void Opm::WellStateFullyImplicitBlackoil::init(Wells const*, Opm::BlackoilState const&, Opm::WellStateFullyImplicitBlackoil const&)
  0.00    290.05     0.00       29     0.00     0.00  std::vector Opm::detail::activePhases(Opm::PhaseUsage const&)
  0.00    290.05     0.00       29     0.00     0.00  Opm::detail::buildAllCells(int)
  0.00    290.05     0.00       29     0.00     0.00  Opm::HelperOps::~HelperOps()
  0.00    290.05     0.00       29     0.00     0.00  void Opm::WellState::init(Wells const*, Opm::BlackoilState const&)
  0.00    290.05     0.00       29     0.00     0.00  std::_Hashtable::clear()
  0.00    290.05     0.00       29     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00       29     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00       29     0.00     0.00  std::vector::~vector()
  0.00    290.05     0.00       29     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00       29     0.00     0.00  std::_Rb_tree::_M_get_insert_unique_pos(std::string const&)
  0.00    290.05     0.00       14     0.00     0.00  void Opm::(anonymous namespace)::writeContainer(std::ostream&, std::vector const&)
  0.00    290.05     0.00       13     0.00     0.00  bool Opm::parameter::ParameterGroup::getDefault(std::string const&, bool const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00       10     0.00     0.00  std::vector Opm::Equil::computeRs(UnstructuredGrid const&, Opm::RegionMapping::CellRange const&, std::vector, std::vector const&, Opm::Equil::Miscibility::RsFunction const&, std::vector)
  0.00    290.05     0.00       10     0.00     0.00  Opm::Details::RK4IVP::RK4IVP(Opm::Details::PhasePressODE::Gas const&, std::array const&, double, int) [clone .constprop.1418]
  0.00    290.05     0.00       10     0.00     0.00  Opm::Details::RK4IVP::RK4IVP(Opm::Details::PhasePressODE::Oil const&, std::array const&, double, int) [clone .constprop.1416]
  0.00    290.05     0.00       10     0.00     0.00  Opm::Details::RK4IVP::RK4IVP(Opm::Details::PhasePressODE::Water const&, std::array const&, double, int) [clone .constprop.1417]
  0.00    290.05     0.00       10     0.00     0.00  void std::vector::emplace_back(std::shared_ptr&&)
  0.00    290.05     0.00        7     0.00     0.00  std::vector::vector(unsigned long, std::vector const&, std::allocator const&)
  0.00    290.05     0.00        7     0.00     0.00  std::vector::_M_fill_insert(__gnu_cxx::__normal_iterator, unsigned long, double const&)
  0.00    290.05     0.00        5     0.00     0.36  std::vector Opm::Equil::phaseSaturations(UnstructuredGrid const&, Opm::Equil::EquilReg const&, Opm::RegionMapping::CellRange const&, Opm::BlackoilPropertiesInterface&, std::vector, std::vector&)
  0.00    290.05     0.00        5     0.00     0.00  void Opm::Details::PhasePressure::oil(UnstructuredGrid const&, Opm::Equil::EquilReg const&, std::array const&, double, Opm::RegionMapping::CellRange const&, std::vector&, double&, double&)
  0.00    290.05     0.00        5     0.00     0.00  std::string Opm::parameter::ParameterGroup::translate(std::pair const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_destroy()
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_dispose()
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_get_deleter(std::type_info const&)
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_destroy()
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_dispose()
  0.00    290.05     0.00        5     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_get_deleter(std::type_info const&)
  0.00    290.05     0.00        4     0.00     0.00  Opm::SatFuncBase::init(std::shared_ptr, int, Opm::PhaseUsage, int)
  0.00    290.05     0.00        4     0.00     0.00  void Opm::SaturationPropsFromDeck::initEPS(std::shared_ptr, std::shared_ptr, int, int const*, double* const&, int, std::vector const&, std::vector&)
  0.00    290.05     0.00        4     0.00     0.00  void std::__uninitialized_default_n_1::__uninit_default_n(Opm::EPSTransforms*, unsigned long)
  0.00    290.05     0.00        4     0.00     0.00  std::vector::resize(unsigned long)
  0.00    290.05     0.00        4     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00        3     0.00     0.00  Opm::phaseUsageFromDeck(std::shared_ptr)
  0.00    290.05     0.00        3     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00        2     0.00     0.00  Opm::PvtConstCompr::initFromWater(std::shared_ptr)
  0.00    290.05     0.00        2     0.00     0.00  Opm::PvtConstCompr::~PvtConstCompr()
  0.00    290.05     0.00        2     0.00     0.00  Opm::RegionMapping::RegionMapping(std::vector const&)
  0.00    290.05     0.00        2     0.00     0.01  void Opm::SaturationPropsFromDeck::init(std::shared_ptr, std::shared_ptr, int, int const*, double* const&, int, int)
  0.00    290.05     0.00        2     0.00     0.00  Opm::SaturationPropsFromDeck::~SaturationPropsFromDeck()
  0.00    290.05     0.00        2     0.00     0.00  Opm::EndscaleWrapper::isReversible() const
  0.00    290.05     0.00        2     0.00     0.00  Opm::EndscaleWrapper::directionSwitch() const
  0.00    290.05     0.00        2     0.00     0.00  Opm::ScalecrsWrapper::isEnabled() const
  0.00    290.05     0.00        2     0.00     0.00  Opm::SaturationPropsFromDeck::numPhases() const
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_destroy()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        2     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        2     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00        2     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00        2     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00        2     0.00     0.00  std::vector::reserve(unsigned long)
  0.00    290.05     0.00        2     0.00     0.00  std::vector::_M_default_append(unsigned long)
  0.00    290.05     0.00        2     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm12AutoDiffGrid16faceCellsToEigenERK16UnstructuredGrid
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm14outputStateVtkERK16UnstructuredGridRKNS_14SimulatorStateEiRKSs
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm23BlackoilModelParametersC2Ev
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm23BlackoilPropsAdFromDeckC2ESt10shared_ptrIKNS_4DeckEES1_IKNS_12EclipseStateEERK16UnstructuredGridb
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm24BlackoilPropsAdInterfaceD2Ev
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm26NewtonIterationBlackoilCPRC2ERKNS_9parameter14ParameterGroupERKN5boost3anyE
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm29NewtonIterationBlackoilSimpleC2ERKNS_9parameter14ParameterGroupERKN5boost3anyE
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZN3Opm5Equil9isConstPcERKNS_27BlackoilPropertiesInterfaceEii
  0.00    290.05     0.00        1     0.00     0.00  _GLOBAL__sub_I__ZNK3Opm26LinearisedBlackoilResidual13sizeNonLinearEv
  0.00    290.05     0.00        1     0.00     0.00  Opm::EclipseState::~EclipseState()
  0.00    290.05     0.00        1     0.00     0.00  void Opm::DerivedGeology::minPvFillProps_(UnstructuredGrid const&, std::shared_ptr, std::vector&)
  0.00    290.05     0.00        1     0.00     0.00  void Opm::DerivedGeology::multiplyHalfIntersections_(UnstructuredGrid const&, std::shared_ptr, std::vector const&, Eigen::Array&, std::vector&)
  0.00    290.05     0.00        1     0.00     0.00  Opm::AdaptiveTimeStepping::AdaptiveTimeStepping(Opm::parameter::ParameterGroup const&, boost::any const&)
  0.00    290.05     0.00        1     0.00     0.00  Opm::BlackoilOutputWriter::writeInit(Opm::SimulatorTimerInterface const&)
  0.00    290.05     0.00        1     0.00     0.01  void Opm::BlackoilPropsAdFromDeck::init(std::shared_ptr, std::shared_ptr, int, int const*, int const*, double* const&, int, bool)
  0.00    290.05     0.00        1     0.00     0.00  Opm::BlackoilPropsAdFromDeck::~BlackoilPropsAdFromDeck()
  0.00    290.05     0.00        1     0.00     0.00  Opm::BlackoilPropsAdInterface::~BlackoilPropsAdInterface()
  0.00    290.05     0.00        1     0.00     0.00  void Opm::initBlackoilSurfvolUsingRSorRV(int, Opm::BlackoilPropertiesInterface const&, Opm::BlackoilState&)
  0.00    290.05     0.00        1     0.00     1.83  void Opm::Equil::DeckDependent::InitialStateComputer::calcPressSatRsRv(Opm::RegionMapping const&, std::vector const&, Opm::BlackoilPropertiesInterface&, UnstructuredGrid const&, double)
  0.00    290.05     0.00        1     0.00     1.83  Opm::Equil::DeckDependent::InitialStateComputer::InitialStateComputer(Opm::BlackoilPropertiesInterface&, std::shared_ptr, std::shared_ptr, UnstructuredGrid const&, double)
  0.00    290.05     0.00        1     0.00     0.00  std::vector Opm::Equil::DeckDependent::equilnum(std::shared_ptr, std::shared_ptr, UnstructuredGrid const&)
  0.00    290.05     0.00        1     0.00     0.00  Opm::Equil::DeckDependent::getEquil(std::shared_ptr)
  0.00    290.05     0.00        1     0.00     0.00  std::string Opm::parameter::ParameterGroup::get(std::string const&, Opm::parameter::ParameterRequirementNone const&) const
  0.00    290.05     0.00        1     0.00     0.00  void std::__shared_ptr::reset(Opm::PvtLiveGas*)
  0.00    290.05     0.00        1     0.00     0.00  std::__shared_count::__shared_count(Opm::PvtLiveOil*)
  0.00    290.05     0.00        1     0.00     0.00  std::__shared_count::__shared_count(Opm::PvtConstCompr*)
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_destroy()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_get_deleter(std::type_info const&)
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_destroy()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_dispose()
  0.00    290.05     0.00        1     0.00     0.00  std::_Sp_counted_ptr_inplace::_M_get_deleter(std::type_info const&)
  0.00    290.05     0.00        1     0.00     0.00  std::vector::vector(unsigned long, std::allocator const&)
  0.00    290.05     0.00        1     0.00     0.00  std::vector::vector(std::vector const&)
  0.00    290.05     0.00        1     0.00     0.00  std::_Rb_tree::_M_erase(std::_Rb_tree_node*)
  0.00    290.05     0.00        1     0.00     0.00  std::_Rb_tree::_M_copy(std::_Rb_tree_node const*, std::_Rb_tree_node*)
  0.00    290.05     0.00        1     0.00     0.00  std::_Rb_tree::_M_get_insert_unique_pos(int const&)
  0.00    290.05     0.00        1     0.00     0.00  std::basic_string std::operator+(std::basic_string const&, char const*)
